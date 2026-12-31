# CafeOS — Master Architecture Specification

> **Version:** 1.0 (Architecture & Planning Phase)  
> **Status:** Draft — Awaiting Human Architecture Approval  
> **Workspace:** `c:\ZAYQON POS`  
> **Implementation Status:** No application code generated.

---

## 1. Executive Summary

**CafeOS** is a commercial, multi-tenant Restaurant Management SaaS platform designed for restaurants, cafes, bars, cloud kitchens, and multi-branch hospitality groups. It consolidates Point of Sale (POS), order management, Kitchen/Bar Display Systems (KDS/BDS), waiter workflows, customer QR table ordering, online and manual payments, inventory and supplier purchasing, reservations and waitlists, delivery/courier dispatch, analytics, staff shifts, SaaS subscriptions, and platform administration into a single cohesive **modular monolith**.

This specification is functionally informed by publicly documented restaurant workflows (including public feature descriptions of Satisfecho POS) while being **100% independently architected** with original code, schema, APIs, UI, and commercially permissive dependencies. Zero AGPL-covered source code, UI expressions, or assets are copied or derived.

---

## 2. Architectural Goals & Non-Goals

### 2.1 Goals
1. **Commercial Multi-Tenancy:** Strict isolation between restaurant businesses (`tenant_id`) and operational branches (`branch_id`) using server-side context derivation, repository enforcement, composite foreign keys, and PostgreSQL Row-Level Security (RLS).
2. **Operational Speed & Reliability:** Fast POS checkout, real-time KDS/BDS ticket updates via Redis Pub/Sub + WebSockets, transactional outbox for reliable event delivery, and atomic stock ledger operations.
3. **Financial Accuracy:** All monetary amounts stored as `BIGINT` integer paise (`₹1.00 = 100 paise`). Immutable historical snapshots on orders and invoices. Complete separation between tenant Razorpay accounts (customer orders) and CafeOS's platform Razorpay account (SaaS subscriptions).
4. **Gradual, Economical Scaling:** Runs on a single Linux VPS with Docker Compose for initial launch (`1 → 5 → 10 → 20 → 100` restaurants) with clean boundaries that permit future horizontal scaling without premature microservices.
5. **Auditability & Security:** Append-only audit logs for sensitive actions, RBAC with branch scoping, encrypted tenant payment secrets at rest, raw-body webhook HMAC verification, and strict rate limiting.

### 2.2 Non-Goals (Phase 1)
- Microservices or Kubernetes orchestration.
- Native iOS/Android mobile apps (responsive web / PWA covers initial needs).
- Automated multi-region active-active high availability (single VPS explicitly does not guarantee HA).
- Copying, forking, or translating Satisfecho POS code or UI.
- Third-party delivery marketplace aggregators (e.g., Zomato/Swiggy live API sync) — *Needs Human Confirmation*.

---

## 3. High-Level System Architecture

```mermaid
flowchart TB
    subgraph Clients["Client Layer"]
        POS["POS / Waiter / Manager Web (Next.js)"]
        KDS["Kitchen & Bar Displays (Next.js)"]
        QR["Guest QR Ordering (Next.js /menu/[token])"]
        Plat["Platform Admin Console (/platform)"]
    end

    subgraph Edge["Edge / Reverse Proxy"]
        Nginx["Nginx (TLS Termination, Rate Limit, Static Cache, WS Upgrade)"]
    end

    subgraph App["Application Tier (Docker Compose)"]
        Web["Next.js App Router (SSR/RSC + Client POS)"]
        API["FastAPI Modular Monolith (/api/v1)"]
        WS["Dedicated WebSocket Service (FastAPI/ASGI)"]
        Worker["Outbox & Background Worker (Python)"]
    end

    subgraph Data["Data & Messaging Tier"]
        PG[("PostgreSQL 16 (Shared Schema + RLS)")]
        Redis[("Redis 7 (Cache, Pub/Sub, Rate Limit, Locks)")]
        Storage["File Storage (Local Volume -> S3-Compatible)"]
    end

    subgraph External["External Services"]
        RzpTenant["Razorpay (Tenant Credentials - Customer Payments)"]
        RzpPlat["Razorpay (Platform Credentials - SaaS Billing)"]
        NotifyExt["SMTP / SMS / WhatsApp Providers (TBD)"]
    end

    POS & KDS & QR & Plat --> Nginx
    Nginx -->|"/ (HTML/JS/Assets)"| Web
    Nginx -->|"/api/v1/*"| API
    Nginx -->|"/ws/*"| WS

    Web -->|"REST /api/v1"| API
    API --> PG
    API --> Redis
    API --> Storage
    API --> RzpTenant
    API --> RzpPlat

    Worker --> PG
    Worker -->|"PUBLISH"| Redis
    Worker --> NotifyExt

    Redis -->|"SUBSCRIBE"| WS
    WS -->|"WSS Events"| POS & KDS & QR
    RzpTenant -.->|"Webhooks (raw body HMAC)"| Nginx
    RzpPlat -.->|"Webhooks (raw body HMAC)"| Nginx
```

---

## 4. Approved Technology Stack

| Layer | Technology | Rationale |
|---|---|---|
| Frontend | Next.js (App Router), React, TypeScript | Single unified web app for POS, KDS, BDS, QR menu, management, and platform admin. |
| Backend | Python 3.12+, FastAPI, SQLAlchemy 2.x (async/sync TBD in ADR-003), Pydantic v2 | Strong typing, automatic OpenAPI docs, high productivity, clean modular architecture. |
| Database | PostgreSQL 16 (single shared DB, shared schema) | ACID transactions, JSONB for snapshots/metadata, Row-Level Security (RLS), `pgcrypto`/UUIDv4/v7 support. |
| Migrations | Alembic | Deterministic, versioned schema migrations with rollback discipline. |
| Cache & Real-Time | Redis 7 + Redis Pub/Sub + Dedicated WebSocket Service | Low-latency pub/sub fan-out, rate limiting, idempotency locks, short-lived cache. |
| Reverse Proxy | Nginx | TLS termination, gzip/brotli, security headers, WebSocket upgrades, webhook buffering controls. |
| Containers | Docker & Docker Compose on Linux VPS | Reproducible single-host deployment with clear upgrade path. |
| Payments | Razorpay | First-class Indian payments (UPI, Cards, Netbanking, Wallets), separate tenant vs. platform credentials. |
| API Style | REST JSON under `/api/v1` | Predictable, cache-friendly, standard HTTP semantics with explicit error envelopes. |

---

## 5. Multi-Tenant Hierarchy & Isolation Model

```
CafeOS Platform (Super Admin plane — tenant_id = NULL for platform-owned config)
  └── Restaurant Group (Optional logical grouping of tenants)
        └── Tenant / Restaurant Business (tenant_id UUID)
              ├── Branch 1 (branch_id UUID)
              │     ├── Floors, Tables, QR Tokens
              │     ├── Active Orders, KDS/BDS Tickets
              │     ├── Branch Inventory, Stock Ledger
              │     ├── Staff Shifts, Reservations, Waitlist
              ├── Branch 2 (branch_id UUID)
              └── Tenant-Wide Resources (Catalog, Roles, Customers, Suppliers, Razorpay Config, Subscription)
```

### Isolation Enforcement (Defense in Depth)
1. **Authentication Boundary:** Staff JWT contains `sub` (user_id), `tid` (tenant_id), `jti`, session ID, and scoped claims. Platform admin JWTs are issued with `scope=platform` and distinct audience/signing context or explicit platform flag validated against DB.
2. **Server-Side Context Derivation:** FastAPI dependencies resolve `RequestContext(user_id, tenant_id, allowed_branch_ids, permissions, role_codes)`. Any `tenant_id` or `branch_id` passed by the client in body/query/header is **never trusted**; it is validated against `RequestContext` and rejected (`403 Forbidden` or `404 Not Found`) on mismatch.
3. **Repository Scoping:** Base repository classes require `tenant_id` (and `branch_id` for branch-owned entities) on every read/write query.
4. **Database Constraints:** Composite unique keys `(tenant_id, id)` and composite foreign keys ensure an order in Tenant A can never reference a product or branch in Tenant B.
5. **PostgreSQL RLS:** Enabled on tenant-scoped tables using session variables `SET LOCAL app.current_tenant_id = '...'` and `app.current_bypass_rls = 'false'` inside each DB transaction.
6. **Guest QR Isolation:** Guest sessions use cryptographically random opaque tokens (`table_qr_tokens.token_hash`), scoped strictly to `(tenant_id, branch_id, table_id, guest_session_id)`. Guests cannot enumerate other tables, orders, or staff endpoints.

---

## 6. Modular Monolith Architecture

All 40 required business domains live inside **one FastAPI backend** under `backend/app/modules/<module_name>/` with strict internal layering:

```
modules/<domain>/
├── models.py        # SQLAlchemy ORM models (owned tables only)
├── schemas.py       # Pydantic request/response DTOs
├── router.py        # FastAPI route handlers (/api/v1/...)
├── service.py       # Business logic & public inter-module interface
├── repository.py    # Tenant-scoped DB queries
├── permissions.py   # Module permission constants & guards
└── tests/           # Unit, integration & tenant-isolation tests
```

Shared infrastructure lives in `backend/app/core/`:
- `config.py`, `database.py`, `rls.py`, `security.py`, `redis.py`, `errors.py`, `pagination.py`, `idempotency.py`, `outbox.py`, `encryption.py`, `clock.py`, `logging.py`.

**Inter-Module Rules:**
- Module A calls Module B's **public service interface** (`BService`), never B's repository or ORM models for mutations.
- No circular imports (enforced in CI via import-graph check).
- Cross-module async side effects (KDS updates, notifications, analytics refresh) publish through the **transactional outbox** in the same DB transaction.

---

## 7. Scaling Roadmap (1 → 100 Restaurants)

| Stage | Active Tenants | Approx. Peak Concurrent WS | Infrastructure Shape | Key Bottleneck Mitigations |
|---|---|---|---|---|
| Stage 1 | 1–5 | ~50–150 | 1 VPS (2–4 vCPU, 4–8 GB RAM), Docker Compose | Proper DB indexes, PgBouncer optional, automated daily DB backups. |
| Stage 2 | 5–20 | ~150–600 | 1 larger VPS (4–8 vCPU, 16 GB RAM) + off-host backups | Redis caching for menus, PgBouncer connection pooling, separate worker process. |
| Stage 3 | 20–100 | ~600–3,000 | Dedicated DB node or managed PostgreSQL + 1–2 app nodes | Read replica for reports/analytics, S3-compatible object storage for images/invoices, 2+ stateless API/WS replicas behind LB. |

**Single-VPS Reality Check:** Phase 1 accepts single-node downtime during host restarts or failures. Automated encrypted backups to off-host storage (`pg_dump` + WAL archiving or snapshots) are mandatory for disaster recovery.

---

## 8. Gaps, Contradictions & Items Needing Human Confirmation

The following items are **not fully specified** by the prompt or publicly available Satisfecho documentation and require human confirmation before implementation:

| ID | Topic | Ambiguity / Open Question | Status |
|---|---|---|---|
| **Q-01** | Tax / GST Compliance | India-specific GST breakdown (CGST/SGST vs. IGST, composition scheme, HSN/SAC codes, sequential FY invoice numbering, e-invoicing threshold)? | **Needs Human Confirmation** |
| **Q-02** | Offline POS Mode | Should POS support local offline queuing (IndexedDB sync) if internet drops, or is always-online assumed for v1? | **Needs Human Confirmation** |
| **Q-03** | Table PIN for QR Ordering | Satisfecho documents optional table PIN security for QR ordering. Should CafeOS require/support rotating table PINs in v1? | **Needs Human Confirmation** |
| **Q-04** | Notification Channels | Which providers for Email (SMTP/SES/Resend), SMS (MSG91/Twilio), and WhatsApp Business API (Meta Cloud API/Gupshup)? | **Needs Human Confirmation** |
| **Q-05** | Delivery & Courier Integrations | Internal fleet tracking only, or third-party dispatch APIs (e.g., Dunzo/Porter/Shadowfax) or aggregator feeds (Zomato/Swiggy)? | **Needs Human Confirmation** |
| **Q-06** | Supplier Portal | Should external suppliers have their own login portal (as noted in Satisfecho public docs), or are suppliers managed internally by restaurant staff only in v1? | **Needs Human Confirmation** |
| **Q-07** | Restaurant Groups | Should `restaurant_groups` span multiple distinct legal `tenants` owned by one holding company, or only group multiple `branches` inside one tenant? (This spec models optional multi-tenant `restaurant_groups` with explicit membership.) | **Needs Human Confirmation** |
| **Q-08** | Currency & Localization | Is INR (`₹`, paise) the only active currency for v1 with multi-currency schema readiness, or must tenants bill in USD/EUR/AED immediately? | **Needs Human Confirmation** |
| **Q-09** | SaaS Subscription Billing Model | Flat monthly/annual plan per tenant, per-branch pricing, or usage/order-based add-ons? Grace period days on failed renewal? | **Needs Human Confirmation** |
| **Q-10** | Thermal Printer / Hardware Integration | Direct ESC/POS network printing, browser WebUSB/WebSerial, or local print-bridge agent for KOT/receipt printing? | **Needs Human Confirmation** |
| **Q-11** | Split Billing & Partial Payments | Required in v1 (split by item, split equally, mixed Cash + UPI)? (Schema supports multiple `payments` per `order`.) | **Needs Human Confirmation** |
| **Q-12** | Licensing Review for Reference Research | Confirm legal team sign-off on clean-room boundary (functional reference only, zero AGPL reuse). | **Needs Human Confirmation** |
| **Q-13** | Data Retention & Soft Delete | Exact retention window for audit logs, tax invoices (often 8 years in India), and anonymization/DPDP Act compliance for customer data. | **Needs Human Confirmation** |

---

## 9. Document Index

1. [MASTER_ARCHITECTURE.md](file:///c:/ZAYQON%20POS/docs/architecture/MASTER_ARCHITECTURE.md) — Executive blueprint, constraints, scaling, open questions
2. [SYSTEM_COMPONENTS.md](file:///c:/ZAYQON%20POS/docs/architecture/SYSTEM_COMPONENTS.md) — Containers, frontend/backend structure, runtime flows
3. [MODULE_SPECIFICATIONS.md](file:///c:/ZAYQON%20POS/docs/architecture/MODULE_SPECIFICATIONS.md) — All 40 domain modules
4. [DATABASE_ERD.md](file:///c:/ZAYQON%20POS/docs/architecture/DATABASE_ERD.md) — Mermaid ER diagrams across all domains
5. [DATABASE_SCHEMA.md](file:///c:/ZAYQON%20POS/docs/architecture/DATABASE_SCHEMA.md) — Exact PostgreSQL tables, columns, constraints, indexes, RLS
6. [API_CONTRACTS.md](file:///c:/ZAYQON%20POS/docs/architecture/API_CONTRACTS.md) — `/api/v1` endpoint contracts, payloads, errors
7. [ROLE_PERMISSION_MATRIX.md](file:///c:/ZAYQON%20POS/docs/architecture/ROLE_PERMISSION_MATRIX.md) — Roles, scopes, permission matrix
8. [BUSINESS_WORKFLOWS.md](file:///c:/ZAYQON%20POS/docs/architecture/BUSINESS_WORKFLOWS.md) — Sequence & state diagrams for core workflows
9. [REALTIME_EVENT_SPECIFICATION.md](file:///c:/ZAYQON%20POS/docs/architecture/REALTIME_EVENT_SPECIFICATION.md) — WebSocket protocol, Redis Pub/Sub, outbox
10. [RAZORPAY_INTEGRATION_SPEC.md](file:///c:/ZAYQON%20POS/docs/architecture/RAZORPAY_INTEGRATION_SPEC.md) — Dual-isolated tenant & platform Razorpay flows
11. [SECURITY_ARCHITECTURE.md](file:///c:/ZAYQON%20POS/docs/architecture/SECURITY_ARCHITECTURE.md) — Threat model, auth, RLS, encryption, OWASP controls
12. [DEPLOYMENT_ARCHITECTURE.md](file:///c:/ZAYQON%20POS/docs/architecture/DEPLOYMENT_ARCHITECTURE.md) — Docker Compose, Nginx, TLS, backups, observability
13. [MODULE_DEPENDENCY_MAP.md](file:///c:/ZAYQON%20POS/docs/architecture/MODULE_DEPENDENCY_MAP.md) — Dependency DAG, integration contracts, forbidden edges
14. [TESTING_STRATEGY.md](file:///c:/ZAYQON%20POS/docs/architecture/TESTING_STRATEGY.md) — Test pyramid, tenant isolation, concurrency, CI gates
15. [THIRD_PARTY_LICENSE_INVENTORY.md](file:///c:/ZAYQON%20POS/docs/architecture/THIRD_PARTY_LICENSE_INVENTORY.md) — Approved licenses, AGPL clean-room rules, review flags
16. [ARCHITECTURE_DECISIONS.md](file:///c:/ZAYQON%20POS/docs/architecture/ARCHITECTURE_DECISIONS.md) — Formal ADRs with rationale and trade-offs
