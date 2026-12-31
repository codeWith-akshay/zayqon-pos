# CafeOS — System Components Specification

> **Version:** 1.0 | **Status:** Draft — Awaiting Human Approval

---

## 1. Runtime Container Topology

All Phase 1 services run inside a single Docker Compose network (`cafeos_internal`) behind Nginx on an isolated `cafeos_edge` network.

| Container | Technology | Responsibility | Exposed Port | Health Check |
|---|---|---|---|---|
| `nginx` | Nginx Alpine | TLS termination, HTTP/2, security headers, rate limit zones, reverse proxy for web/API/WS, webhook passthrough | `80`, `443` (public) | `nginx -t` + `/healthz` |
| `web` | Next.js (Node 20 Alpine, standalone output) | Serves App Router SSR pages, RSC payloads, static assets for all portals | `3000` (internal) | `GET /api/health` |
| `api` | FastAPI + Gunicorn/Uvicorn workers | REST API `/api/v1/*`, auth, RBAC, business rules, Razorpay API calls & webhook ingestion | `8000` (internal) | `GET /api/v1/health/ready` |
| `ws` | FastAPI/ASGI WebSocket service | Persistent authenticated WebSocket connections, Redis Pub/Sub fan-out, presence & heartbeat | `8001` (internal) | `GET /ws/health` |
| `worker` | Python background worker | Transactional outbox relay → Redis Pub/Sub, webhook retry processor, notifications dispatcher, scheduled jobs (expiry, digests) | None | Heartbeat key in Redis |
| `postgres` | PostgreSQL 16 Alpine | Primary persistent store, shared schema multi-tenancy, RLS | `5432` (internal only) | `pg_isready` |
| `redis` | Redis 7 Alpine (`appendonly yes`) | Pub/Sub broker, menu/permission cache, rate-limit counters, distributed locks, idempotency cache | `6379` (internal only) | `redis-cli ping` |

---

## 2. Frontend Architecture (Single Next.js App Router)

### 2.1 Route Topology

```
frontend/src/app/
├── (public)/
│   ├── login/page.tsx                  # Staff & tenant owner login
│   ├── forgot-password/page.tsx        # Password reset request
│   ├── reset-password/page.tsx         # Token-based reset
│   ├── reserve/[branchSlug]/page.tsx   # Public online reservation widget
│   └── menu/[token]/page.tsx           # Customer QR ordering app (guest session)
├── (workspace)/                        # Authenticated tenant/branch layout
│   ├── dashboard/page.tsx              # KPI summary, active alerts, live sales
│   ├── pos/page.tsx                    # High-speed touch POS terminal
│   ├── orders/page.tsx                 # Active & historical orders, refunds
│   ├── kitchen/page.tsx                # Full-screen KDS (audio alerts, station filters)
│   ├── bar/page.tsx                    # Full-screen BDS (beverage tickets)
│   ├── waiter/page.tsx                 # Assigned tables, call-waiter alerts, quick order
│   ├── tables/page.tsx                 # Visual floor editor, table groups, QR generation
│   ├── inventory/page.tsx              # Stock items, recipes, ledger, wastage, adjustments
│   ├── suppliers/page.tsx              # Vendors & purchase orders (GRN receiving)
│   ├── reservations/page.tsx           # Bookings calendar & digital waitlist
│   ├── delivery/page.tsx               # Delivery queue & courier assignment
│   ├── reports/page.tsx                # Sales, tax, margin, shift & branch analytics
│   ├── staff/page.tsx                  # Staff accounts, roles, shifts
│   ├── customers/page.tsx              # CRM directory, order history, loyalty notes
│   ├── settings/page.tsx               # Branch, tax, menu, Razorpay, printer, i18n
│   └── subscription/page.tsx           # Current plan, invoices, Razorpay plan upgrade
└── (platform)/
    └── platform/                       # Platform super-admin only
        ├── page.tsx                    # Platform overview & SaaS metrics
        ├── tenants/page.tsx            # Tenant provisioning, suspend/resume
        ├── plans/page.tsx              # Subscription plan & feature management
        ├── subscriptions/page.tsx      # Active billing, dunning, invoices
        └── audit/page.tsx              # Cross-tenant platform audit viewer
```

### 2.2 Frontend Structural Principles
- **Feature-Sliced Modules:** `src/features/<domain>/` holds domain API hooks, types, validation schemas (`zod`), and UI components.
- **Shared Design System:** `src/components/ui/` contains accessible primitives (buttons, modals, drawers, data tables, toasts, numpad, status badges) with keyboard-first POS shortcuts.
- **State Separation:**
  - *Server state:* TanStack Query (or equivalent MIT library) with cache keys scoped by `['tenant', tenantId, 'branch', branchId, ...]`.
  - *Real-time sync:* Single WebSocket manager hook per workspace route; upon reconnect or sequence gap, invalidates relevant REST query keys.
  - *Local UI state:* POS cart draft (cleared after order submit), modal/drawer toggles, KDS sound mute toggle.
- **Zero Secrets & Zero Authoritative Math:** Frontend previews cart subtotals for UX only; displayed payable totals are reconciled against backend-calculated order quotes and confirmed totals.

---

## 3. Backend Architecture (FastAPI Modular Monolith)

### 3.1 Proposed Directory Layout

```
backend/
├── app/
│   ├── main.py                  # FastAPI app factory, middleware, router mounting
│   ├── ws_main.py               # Dedicated WebSocket ASGI entrypoint
│   ├── worker_main.py           # Outbox relay + background jobs entrypoint
│   ├── core/                    # Shared infra (no business domain imports)
│   │   ├── config.py            # Pydantic Settings (env-driven)
│   │   ├── database.py          # SQLAlchemy engine, sessionmaker, transaction helper
│   │   ├── rls.py               # SET LOCAL tenant/branch session variable helpers
│   │   ├── security.py          # Argon2id hashing, JWT issue/verify, CSRF/guest tokens
│   │   ├── encryption.py        # Envelope/Fernet/AES-256-GCM secret encryption at rest
│   │   ├── redis.py             # Redis pool, Pub/Sub helpers, distributed lock
│   │   ├── errors.py            # Canonical ApiError & exception handlers
│   │   ├── idempotency.py       # Idempotency-Key persistence & replay helper
│   │   ├── outbox.py            # Transactional outbox writer
│   │   ├── pagination.py        # Cursor & offset pagination envelopes
│   │   └── observability.py     # Structured JSON logging, request_id, metrics
│   └── modules/                 # 40 independent domain modules
│       ├── auth/
│       ├── tenants/
│       ├── branches/
│       └── ... (full list in MODULE_SPECIFICATIONS.md)
├── alembic/                     # Database migrations (post-approval only)
└── tests/                       # Cross-module, security, RLS & load tests
```

### 3.2 Request Lifecycle Pipeline

1. **Nginx** terminates TLS, attaches `X-Request-ID`, enforces edge rate limits, preserves raw request body on webhook paths.
2. **RequestID & Structured Logging Middleware** binds `request_id`, route, method, latency.
3. **CORS & Security Headers Middleware** enforces strict origin allowlist (no wildcard credentials).
4. **Auth Dependency** verifies Bearer JWT (or secure HttpOnly cookie) or Guest QR Session token.
5. **Context & RLS Dependency** loads active tenant/branch status (cached briefly in Redis), validates subscription entitlements, verifies `branch_id` membership, and sets PostgreSQL `SET LOCAL app.current_tenant_id`.
6. **Permission Guard** (`require_permission("orders.create")`) verifies RBAC grant for the active branch/tenant.
7. **Idempotency Middleware** (on mutating financial/order endpoints) checks `Idempotency-Key` scoped to `(tenant_id, endpoint, key)`.
8. **Route Handler → Domain Service → Repository** executes business logic inside a single ACID transaction, writing domain rows + `audit_logs` + `outbox_events`.
9. **Response Serialization** returns typed Pydantic schema with consistent error envelope on failure.

---

## 4. Shared Error Envelope

All `/api/v1` non-2xx responses use a single predictable format:

```json
{
  "error": {
    "code": "INSUFFICIENT_STOCK",
    "message": "Insufficient stock for Paneer (200g required, 120g available).",
    "details": {
      "ingredient_id": "0194...",
      "required_qty": "200.000",
      "available_qty": "120.000"
    },
    "request_id": "req_9f2a4c..."
  }
}
```

Standard error codes include: `UNAUTHENTICATED` (401), `FORBIDDEN` (403), `SUBSCRIPTION_RESTRICTED` (402), `NOT_FOUND` (404), `CONFLICT` (409), `IDEMPOTENCY_CONFLICT` (409), `VALIDATION_ERROR` (422), `RATE_LIMITED` (429), `EXTERNAL_PAYMENT_ERROR` (502), `INTERNAL_ERROR` (500).

---

## 5. Worker & Outbox Processor Components

| Component | Interval / Trigger | Responsibility |
|---|---|---|
| Outbox Relay | Continuous polling (`SELECT ... FOR UPDATE SKIP LOCKED`, 200ms backoff) | Reads `outbox_events` (`status='pending'`), publishes JSON payload to Redis Pub/Sub channel, marks `published`. Retries with exponential backoff up to 10 attempts, then `dead_letter`. |
| Webhook Processor | Triggered via outbox / queue after raw signature verify | Processes `webhook_events` (`razorpay_tenant`, `razorpay_platform`) idempotently outside the HTTP request timeout. |
| Notification Dispatcher | Outbox event consumer | Sends Email/SMS/WhatsApp alerts (reservation confirmed, waitlist ready, low stock, subscription renewal). |
| Scheduled Jobs | Cron-like loop (advisory-locked so only 1 replica executes) | Expire stale guest QR sessions, flag overdue purchase orders, enforce subscription grace periods, trigger daily summary snapshots, purge expired idempotency keys. |
