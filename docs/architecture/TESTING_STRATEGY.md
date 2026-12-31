# CafeOS — Testing Strategy

> **Version:** 1.0 | **Status:** Draft — Awaiting Human Approval

---

## 1. Test Pyramid & Quality Targets

| Layer | Tools (Permissive Licenses) | Scope | Target |
|---|---|---|---|
| **Unit Tests** | `pytest`, `vitest` | Tax/paise math, rounding, state machines, permission checks, encryption helpers, recipe cost calculations | Fast (< 15s), ≥ 90% on financial/core logic |
| **Integration Tests** | `pytest` + real PostgreSQL 16 & Redis 7 containers | Repositories, RLS policies, composite FKs, Alembic upgrade/downgrade, API contracts, outbox emission | Every module before merge |
| **Security & Tenant-Isolation Tests** | `pytest` security suite | Cross-tenant IDOR matrix, branch boundary checks, guest QR isolation, privilege escalation, webhook HMAC forgery | **100% pass (CI blocker)** |
| **Concurrency Tests** | `pytest` + `asyncio`/threaded barriers | Simultaneous stock deductions, duplicate order `Idempotency-Key`, double checkout verify + webhook race, refund over-limit race | Zero negative stock / zero double-charge |
| **End-to-End (E2E) Tests** | Playwright (Apache-2.0) | Login → POS order → KDS bump → Razorpay sandbox/mock verify → Refund → GRN stock-in → QR guest flow | Core happy & failure paths |
| **Load / Smoke Tests** | `k6` or `locust` (MIT) | Peak dinner rush simulation (orders/sec, WS fan-out latency < 500ms p95) | Run before Stage 2/3 milestones |

---

## 2. Mandatory Tenant-Isolation Test Matrix

Every new tenant-owned or branch-owned endpoint must pass automated tests proving:
1. **Tenant A cannot `GET / PATCH / DELETE` Tenant B's UUID** (returns `404` or `403`, never leaks existence/data).
2. **Forged `tenant_id` in request body/query/header** is ignored or rejected.
3. **Branch A staff cannot access Branch B** within the same tenant unless assigned.
4. **PostgreSQL RLS direct-query check:** Running `SELECT` without `app.current_tenant_id` set returns `0` rows as `cafeos_app`.
5. **Guest QR session for Table 1** cannot read Table 2's orders or call any staff endpoint (`401`/`403`).
6. **Tenant Razorpay keys never cross-load** and are never returned unmasked or written to logs/audits.

---

## 3. Financial & Payment Verification Tests

- Tax-inclusive vs. tax-exclusive calculations with CGST/SGST remainder distribution (sum of line taxes + rounding == `total_paise`).
- Razorpay webhook signature check: tampered 1 byte in raw body → `400 Bad Request`.
- Duplicate webhook `provider_event_id` → `200 OK`, zero duplicate `payment_transactions` or `paid_paise` increments.
- Tenant webhook endpoint rejects payloads signed with Platform webhook secret (and vice versa).
- Partial refunds summing > `amount_paise` → `409 Conflict` / `422`.

---

## 4. Architecture & Hygiene CI Gates

1. **Import Graph Check:** Fails if circular module imports or forbidden edges (e.g., `payments` ↔ `subscriptions`, direct `repository` cross-imports) are introduced.
2. **Permission Coverage Audit:** Fails if any non-public FastAPI route lacks an explicit permission dependency.
3. **Migration Roundtrip:** `alembic upgrade head` → `downgrade -1` → `upgrade head` on clean DB.
4. **Lint & Type Check:** `ruff`, `mypy`, `eslint`, `tsc --noEmit`.
5. **Dependency License Scan:** `pip-licenses` / `license-checker` flags AGPL/GPL/unknown licenses.
