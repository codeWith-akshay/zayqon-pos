# CafeOS — Architecture Decision Records (ADRs)

> **Version:** 1.0 | **Status:** Draft — Awaiting Human Approval

---

### ADR-001: Modular Monolith over Microservices
- **Status:** Accepted (by specification)
- **Context:** Initial target is 1 → 5 → 20 → 100 restaurants on a single VPS with small team velocity.
- **Decision:** Build one FastAPI backend organized into 40 isolated domain modules with strict DAG boundaries and a transactional outbox.
- **Consequences:** Single ACID transaction spans order creation + snapshots + stock ledger + outbox; simpler deployment and debugging. Requires discipline + CI import-graph checks to prevent spaghetti coupling.

### ADR-002: Shared-Database, Shared-Schema Multi-Tenancy with Composite FKs + RLS
- **Status:** Proposed
- **Context:** SaaS platform needs economical single-DB hosting while guaranteeing strict tenant isolation.
- **Decision:** Every tenant-owned table carries `tenant_id`, composite `UNIQUE (tenant_id, id)` FKs, repository-level scoping, and PostgreSQL `FORCE ROW LEVEL SECURITY` driven by `SET LOCAL app.current_tenant_id`.
- **Consequences:** Strong defense in depth with low infra overhead. Migrations and worker jobs must handle `cafeos_migrator` vs. `cafeos_app` roles carefully.

### ADR-003: SQLAlchemy 2.x Execution Model (Async vs. Sync)
- **Status:** Proposed — **Needs Human Confirmation**
- **Context:** FastAPI supports both async (`asyncpg`) and sync (`psycopg`) SQLAlchemy.
- **Recommendation:** Use **async SQLAlchemy 2.x + `asyncpg` (Apache-2.0)** for clean WebSocket/API concurrency and permissive licensing.
- **Trade-off:** Requires strict async session hygiene (no lazy-loading relationships).

### ADR-004: UUID Primary Keys & Integer Paise Money
- **Status:** Accepted (by specification)
- **Context:** Multi-tenant APIs must avoid enumerable integer IDs and floating-point rounding bugs.
- **Decision:** `UUID` PKs (prefer app-generated UUIDv7 for B-tree locality) and `BIGINT` paise (`₹1.00 = 100`) for all monetary columns; `INTEGER` basis points for percentages.
- **Consequences:** Zero floating-point drift; safe public URL references.

### ADR-005: Transactional Outbox + Redis Pub/Sub + Dedicated WS Service
- **Status:** Proposed
- **Context:** Real-time KDS/BDS updates must never publish phantom events for rolled-back transactions, and WS connections should not block API workers.
- **Decision:** Write domain events to `outbox_events` in the same DB transaction; a separate `worker` relays them to Redis Pub/Sub; a dedicated `ws` ASGI container fans out to authorized sockets. Clients always refresh REST state on reconnect.
- **Consequences:** At-least-once reliable delivery; ~200ms typical relay latency; zero ghost tickets.

### ADR-006: Complete Isolation of Tenant vs. Platform Razorpay Flows
- **Status:** Accepted (by specification)
- **Context:** Mixing customer food payments with CafeOS SaaS billing creates severe financial, tax, and security risks.
- **Decision:** Separate modules (`payments` vs. `subscriptions`), separate tables (`payments` vs. `subscription_payments`), separate encrypted credential stores, and separate webhook endpoints (`/webhooks/razorpay/tenant/{tenant_id}` vs. `/webhooks/razorpay/platform`).
- **Consequences:** Zero risk of cross-account charge or refund; slightly more boilerplate, enforced by CI forbidden-edge checks.

### ADR-007: Immutable Append-Only Financial & Stock Ledgers
- **Status:** Accepted
- **Context:** Auditing disputes, wastage, and cash variance requires provable history.
- **Decision:** `stock_movements`, `order_status_history`, `order_item_status_history`, `payment_transactions`, `cash_drawer_movements`, and `audit_logs` are append-only (no `UPDATE`/`DELETE` grants for `cafeos_app`). Corrections post offsetting entries.
- **Consequences:** High auditability and safe concurrent reconciliation.

### ADR-008: Redis Licensing Pin (7.2 BSD-3 vs. Valkey)
- **Status:** Open — **Needs Human Confirmation**
- **Context:** Redis 7.4+ moved away from BSD-3-Clause to dual RSALv2/SSPLv1.
- **Decision Options:** Pin **Redis 7.2.x (BSD-3-Clause)** for Phase 1, or adopt **Valkey 8.x (BSD-3-Clause)** as a drop-in replacement.

### ADR-009: File Storage Abstraction (Local Volume → S3-Compatible)
- **Status:** Proposed
- **Context:** Phase 1 runs on one VPS; Phase 3 scales to multiple app nodes.
- **Decision:** Abstract file I/O behind `StorageAdapter` (`LocalVolumeAdapter` now, `S3CompatibleAdapter` later) with metadata stored in the `files` table.
- **Consequences:** Zero business-logic rewrite when migrating to object storage.

### ADR-010: Single Next.js App Router for All Web Surfaces
- **Status:** Accepted (by specification)
- **Context:** Staff POS, KDS, BDS, waiter, QR menu, and platform admin share auth primitives, design system, and TypeScript types.
- **Decision:** One Next.js App Router app with route groups `(public)`, `(workspace)`, and `(platform)`, code-split per route.
- **Consequences:** Fast unified maintenance; strict client-side route guards backed by server-side RBAC.
