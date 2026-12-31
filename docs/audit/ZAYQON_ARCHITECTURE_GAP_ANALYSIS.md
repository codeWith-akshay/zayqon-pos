# ZAYQON POS — Architecture Gap Analysis

> **Product Name:** **ZAYQON POS**  
> **Document Type:** Documentation-Only Architecture Gap Analysis  
> **Commercial Model:** Closed-source, multi-tenant commercial SaaS  
> **Status:** Draft — Awaiting Explicit Human Approval  
> **Implementation Status:** Zero application code generated. Zero existing architecture documents modified.

---

## 1. Executive Summary

This document analyses the gaps between:
1. The **16 existing architecture documents** under `docs/architecture/` (which currently contain outdated branding from an earlier draft name and pre-date the confirmed V1 scope decisions).
2. The **verified findings** in [SATISFECHO_SOURCE_CODE_AUDIT.md](file:///c:/ZAYQON%20POS/docs/audit/SATISFECHO_SOURCE_CODE_AUDIT.md) (read-only inspection of the AGPL-3.0 reference repository at commit `7b80fc295b53fb70eb0340422fce1044d5c3428d`, v2.3.172).
3. The **five confirmed ZAYQON POS product and architecture decisions** and approved recommendations.

### Key Findings at a Glance

- **Branding Drift (Mandatory Fix):** All 16 documents under `docs/architecture/` use the previous draft name instead of **ZAYQON POS**.
- **Major V1 Scope Additions Required in Docs:**
  - **Offline POS (V1):** Previously deferred as an open question (`Q-02`); now **confirmed for V1**. Requires PWA/service worker caching, IndexedDB order store, client-generated UUIDs, idempotent sync states, backoff retries, stale-stock/report indicators, and clear separation between offline cash recording and online gateway payments.
  - **Authentication 2FA & Recovery Codes (V1):** Previously mentioned only as "MFA readiness"; now **confirmed for V1** (TOTP-based 2FA + single-use hashed recovery codes; WebAuthn/passkeys deferred to V2).
- **Major V1/V2 Boundary Clarifications Required in Docs:**
  - **Inventory:** Basic single-location-per-branch stock management + append-only stock movement ledger in **V1**; multi-warehouse, batch/expiry tracking, warehouse transfers, and advanced recipe costing deferred to **V2**.
  - **Multi-Tenancy:** Confirmed **One Tenant → Multiple Branches** (do **not** auto-introduce `RestaurantGroup`). Existing docs include `restaurant_groups` and `restaurant_group_members`, which must be flagged as optional/deferred rather than core V1.
- **Unresolved Architectural Decisions:** Offline conflict resolution, device registration, India GST/HSN/SAC compliance, thermal printing approach, subscription grace period, notification provider, data retention/privacy policy, PostgreSQL 16 vs. 18, SQLAlchemy driver (`asyncpg` vs. `psycopg`), and Redis 7.2 vs. Valkey licensing.
- **Legal Risk (Critical):** Satisfecho POS is **AGPL-3.0**. ZAYQON POS is intended to be **closed-source commercial software**. No Satisfecho source code, UI, assets, tests, or documentation may be copied or adapted. Qualified IP/OSS legal review is required before implementation begins.

---

## 2. Confirmed Architecture Decisions

The following five decisions are **confirmed** and must not be replaced by the Satisfecho POS architecture:

| # | Area | Confirmed Decision for ZAYQON POS | Prior Draft Status | Required Action |
|---|---|---|---|---|
| 1 | **Frontend** | **Next.js** (React, TypeScript, App Router) | Already specified | Retain; add PWA/service worker + IndexedDB architecture |
| 2 | **Multi-Tenancy** | **One Tenant → Multiple Branches** | Already specified (`restaurant_groups` also included) | Retain; remove automatic `RestaurantGroup` assumption |
| 3 | **Offline POS** | **Include in V1** | Open question (`Q-02`) | Add full offline-first POS V1 specification across docs |
| 4 | **Inventory** | **Basic stock management in V1; advanced inventory in V2** | Combined with recipes/POs/margins without V1/V2 split | Split schema, APIs, modules, and workflows cleanly into V1 vs. V2 |
| 5 | **Authentication** | **2FA (TOTP) and recovery codes in V1; passkeys (WebAuthn) in V2** | Listed as "MFA readiness" only | Add TOTP 2FA, recovery code tables/APIs/security rules in V1; defer passkeys to V2 |

> **Important Distinction:** Making 2FA mandatory for platform administrators and tenant owners is a **recommendation**, not yet a confirmed decision.

---

## 3. Satisfecho POS Audit Findings Relevant to This Analysis

Source of truth: [SATISFECHO_SOURCE_CODE_AUDIT.md](file:///c:/ZAYQON%20POS/docs/audit/SATISFECHO_SOURCE_CODE_AUDIT.md).

> **Verification Caveat:** The presence of a file, class, or route in the Satisfecho POS audit **does not** prove it is production-ready, bug-free, or adequately tested. Implementation correctness and test coverage require independent verification if ever evaluated conceptually.

| Dimension | Satisfecho POS Audit Finding (AGPL-3.0) | Current ZAYQON POS Docs | Relevance / Decision |
|---|---|---|---|
| **Frontend Stack** | Angular 22.3.4 + SSR + AG Grid (`49` route dirs) | Next.js + React + TypeScript | **Do not adopt.** Next.js is confirmed. |
| **Backend Layout** | Flat `back/app/` (`169` `.py` files, `9,503`-line `main.py`, `55` routers) | Modular monolith (`40` domain modules, strict DAG) | **Do not adopt.** Keep clean modular monolith boundaries. |
| **ORM & DB Driver** | SQLModel + sync `psycopg` (`LGPL-3.0`) | SQLAlchemy 2.x (driver TBD: `asyncpg` vs. `psycopg`) | **Retain SQLAlchemy.** Prefer `asyncpg` (Apache-2.0) pending confirmation. |
| **Database & Migrations** | PostgreSQL 18, integer PKs, **183 custom SQL files** (no Alembic) | PostgreSQL 16, UUID PKs, Alembic | **Retain UUIDs + Alembic.** Verify PG 16 vs. 18 target. |
| **Tenant Model** | **Single `Tenant` per venue** + `RestaurantGroup` + `BranchHubFulfillment` | **One Tenant → Multiple Branches** | **Do not adopt.** Confirmed ZAYQON POS model is Tenant → Branches. |
| **RLS & Outbox** | **No PostgreSQL RLS**; **no transactional outbox** found in migrations | `FORCE RLS` + `outbox_events` proposed | **Retain as ZAYQON POS strengths** (defense in depth & reliable events). |
| **Edge Proxy** | HAProxy 2.8 | Nginx | **Retain Nginx** (approved stack). |
| **Realtime** | Dedicated `ws-bridge` (port `8021`) + Redis Pub/Sub (`3` coarse channel patterns) + fail-closed `/internal/validate-staff-ws` check | Dedicated `ws` service + Redis Pub/Sub (`8` fine-grained channels) + outbox | **Insight:** Fail-closed session validation on WS connect/revocation is a strong pattern to evaluate independently. |
| **Authentication** | `bcrypt`, `python-jose`, TOTP (`pyotp`), OTP recovery codes, WebAuthn/passkeys, `RefreshTokenFamily`, `token_version` | Argon2id, JWT, refresh rotation, "MFA readiness" | **Gap confirmed:** ZAYQON POS needs TOTP 2FA + hashed single-use recovery codes in V1; passkeys in V2. |
| **Offline Orders** | `OfflineOrderIdempotency` model & `offline_order_service.py` exist | Deferred as `Q-02` | **Gap confirmed:** Offline POS is now **confirmed for V1**. |
| **Inventory** | Multi-warehouse (`Warehouse`, `WarehouseStock`), `InventoryBatch`, `WarehouseTransfer`, `ProductRecipe`, `InventoryTransaction` | Branch balance + `stock_movements` + `recipes` + POs/GRNs | **Boundary clarified:** Basic ledger in V1; multi-warehouse/batches/transfers/advanced costing in V2. |
| **Payments** | Stripe + Revolut (`guest_payment_webhooks.py` vs. `saas_billing.py`) | Razorpay (tenant `payments` vs. platform `subscriptions`) | **Pattern matches:** Dual payment isolation is confirmed for Razorpay. |
| **Fiscal / Delivery Stubs** | Spain VeriFactu (`Fiskaly`), German TSE (`dsfinvk_export_stub`), delivery `StubDeliveryAdapter` | India GST/HSN/SAC open (`Q-01`), in-house delivery | **Not applicable to copy.** India tax rules remain unresolved. |
| **License** | **AGPL-3.0** | Closed-source commercial SaaS | **Hard legal boundary.** See Section 13. |

---

## 4. Current ZAYQON POS Architecture Summary

Summary of the **existing 16 documents** under `docs/architecture/` (before applying any changes):

- **Stack:** Next.js App Router, FastAPI modular monolith, SQLAlchemy 2.x, PostgreSQL 16 (shared schema + composite FKs + `FORCE RLS`), Alembic, Redis 7 + dedicated WS service, Docker Compose, Nginx, Razorpay, `/api/v1` REST prefix.
- **Scope currently drafted:** `40` modules, `76` database tables, `152` documented REST route/method pairs, `11` seeded roles, `8` WebSocket channel patterns, `10` ADRs (`ADR-001`–`ADR-010`).
- **Critical flaws/drift in current drafts:**
  1. Uses the previous draft product name throughout all 16 files.
  2. Omits confirmed **Offline POS V1** architecture, IndexedDB schema, sync API endpoints, and sync events.
  3. Omits confirmed **TOTP 2FA + hashed recovery codes V1** tables, endpoints, workflows, and security rules.
  4. Lacks an explicit **V1 vs. V2 Inventory boundary** (mixes basic stock ledger with recipe costing and margin reporting).
  5. Includes `restaurant_groups` and `restaurant_group_members` in core schema/modules despite no decision requiring automatic grouping.
  6. Does not document WS-side fail-closed session/token revocation checks matching the HTTP session revocation guarantee.
  7. References Redis 7.x broadly without finalizing the BSD-3 (Redis 7.2) vs. Valkey decision (`ADR-008`).

---

## 5. Detailed Gap Analysis

| Gap ID | Domain | Current ZAYQON POS Docs | Target Requirement / Recommendation | Severity | Type |
|---|---|---|---|---|---|
| **GAP-01** | Branding | Previous draft name across 16 docs | Rename consistently to **ZAYQON POS** | High | Mandatory |
| **GAP-02** | Offline POS (V1) | `Q-02` open question only | Full offline-first PWA + IndexedDB + UUID + idempotent sync + backoff + stale warnings + cash-only offline | Critical | Mandatory |
| **GAP-03** | Auth 2FA (V1) | "MFA readiness" note only | TOTP setup/verify/disable + hashed single-use recovery codes + session revocation; passkeys = V2 | Critical | Mandatory |
| **GAP-04** | Inventory V1/V2 | All inventory + recipes + margins grouped together | Basic stock tracking/ledger/alerts in V1; multi-warehouse, batches/expiry, transfers, advanced recipe costing in V2 | High | Mandatory |
| **GAP-05** | Multi-Tenancy | `restaurant_groups` modeled as core Tier 6 module | One Tenant → Multiple Branches core; remove automatic `RestaurantGroup` assumption (mark optional/deferred) | Medium | Mandatory |
| **GAP-06** | WS Session Revocation | Checks JWT/branch on connect only | Verify active session/token version fail-closed on WS connect and push disconnect/revoke on logout or password/2FA reset | High | Recommended |
| **GAP-07** | Sync Event Taxonomy | No offline sync events | Evaluate `order.sync.requested`, `order.sync.completed`, `order.sync.failed`, `inventory.stock.updated`, `branch.device.reconnected` | Medium | Recommended |
| **GAP-08** | Offline Device Auth | Not modeled | Define device registration, revocation, and branch scoping for offline-capable POS terminals | High | Open Decision |
| **GAP-09** | Mandatory 2FA Policy | Not specified | Recommend mandatory 2FA for `platform_admin` and `tenant_owner` (not yet confirmed) | Medium | Open Decision |
| **GAP-10** | Legal / Clean-Room | Generic mention of reference product | Explicitly reflect AGPL-3.0 audit findings, contamination risks, and legal-review gate (do not claim legally approved) | Critical | Mandatory |
| **GAP-11** | Dependency Licenses | `asyncpg` vs. `psycopg` & Redis 7.2 vs. Valkey open | Resolve permissive driver & Redis/Valkey pins before coding | High | Open Decision |
| **GAP-12** | India Tax / Compliance | `Q-01` placeholder | Define GST/CGST/SGST/IGST, HSN/SAC, FY sequential invoice numbering, retention | High | Open Decision |

---

## 6. Offline POS V1 Architecture Proposal

> **Scope Boundary:** Offline POS V1 covers **single-terminal/browser POS continuity** for order capture and cash recording during internet outages. **It does NOT claim that offline KDS, BDS, or customer QR ordering will work without local LAN infrastructure** (which is out of scope for V1).

### 6.1 Client-Side Stack (Next.js PWA)
- **Service Worker (PWA):** Pre-caches app shell (POS route assets, JS/CSS, icons) and serves fallback UI when `navigator.onLine` is `false` or API health fails.
- **IndexedDB Store (Structured Stores):**
  - `catalog_cache`: Branch menu categories, products, variants, modifiers, 86/availability flags, `synced_at`.
  - `tax_config_cache`: Active tax profiles, components, service charge, rounding mode, `synced_at`.
  - `branch_cache`: Branch metadata, receipt prefix, operating hours, currency, allowed payment methods.
  - `inventory_snapshot_cache`: Last-known stock quantities + `synced_at` (displayed strictly with **stale-stock warning banner**).
  - `offline_orders`: Queued orders with client-generated **UUIDv4/v7 `order_id`**, unique **`idempotency_key`**, full **price & tax snapshots**, `sync_state`, `attempt_count`, `next_retry_at`, `last_error`, `created_at_client`, `device_id`.
  - `sync_log`: Immutable local audit of sync attempts and server rejections (never silently deleted).

### 6.2 Sync State Machine

```mermaid
stateDiagram-v2
    [*] --> pending: Order saved offline (UUID + Idempotency-Key)
    pending --> syncing: Connectivity detected / Sync worker claims row
    syncing --> synced: Server 200/201 (authoritative order confirmed)
    syncing --> pending: Transient error (5xx / network timeout) -> exp. backoff
    syncing --> failed: Validation/conflict/4xx rejection (preserved for review)
    failed --> pending: Manual cashier/manager retry after resolution
    synced --> [*]
```

### 6.3 Mandatory Offline V1 Rules & Safeguards
1. **Authoritative Server Validation:** When syncing, the backend re-validates tenant/branch access, order totals, tax rules, and idempotency. If server pricing differs from cached snapshot, the server flags a **price variance** for reconciliation rather than silently overwriting the receipt given to the customer.
2. **Idempotency & Deduplication:** Every offline order submits `Idempotency-Key` + client-generated UUID `id`. Backend persists in `idempotency_keys` / `orders` unique constraint so retries never double-create orders or double-deduct stock.
3. **Never Silently Delete Failed Orders:** Rejected (`failed`) orders remain permanently visible in an **"Offline Sync Errors"** queue with full reason codes for manager review/export.
4. **Retry with Exponential Backoff:** `2s → 4s → 8s → 16s → 32s → max 5m` with random jitter; respects browser `online` event and manual **"Sync Now"** trigger.
5. **Payment Restrictions:**
   - **Cash orders** may be recorded offline (`method='cash'`, marked `payment_sync_state='offline_recorded'`) and reconciled against the cash drawer shift upon sync.
   - **Online Razorpay payments** **require live internet connectivity** and server + gateway confirmation. Checkout button disables online gateway mode when offline.
6. **Stale Data Warnings:**
   - **Inventory:** Display visible banner/badge showing last sync timestamp (`"Stock counts as of HH:MM — may be stale"`).
   - **Reports:** Any locally cached dashboard/report figures must clearly state `"Offline / cached view — live figures require connection"`.

### 6.4 Key Offline Risks
| Risk | Impact | Mitigation |
|---|---|---|
| **Clock skew on POS device** | Wrong order timestamps / sequence | Record both `created_at_client` and authoritative `synced_at_server` (UTC). |
| **Stale menu price / tax rate changed while offline** | Receipt mismatch vs. server | Preserve immutable client snapshot; flag discrepancy on sync; never silently alter printed cash receipts. |
| **Concurrent overselling across 2 offline terminals** | Negative stock on sync | Server accepts/flags negative stock variance per policy and triggers low-stock/oversell alert for manager reconciliation. |
| **Browser storage eviction / cleared cache** | Lost unsynced orders | Request `navigator.storage.persist()`; warn cashier strongly before logout/clear if `pending` or `failed` > 0; periodic count badge. |
| **Device theft / unauthorized offline access** | Data exposure on IndexedDB | Require short-TTL session, encrypt sensitive local payloads where feasible, minimize PII cached offline, support server-side device revocation. |

---

## 7. Basic Inventory V1 / V2 Boundary

> **Recommendation:** Do **not** rely solely on a mutable `qty_on_hand` column. Even in V1, maintain an **immutable append-only `stock_movements` ledger** alongside the locked branch balance row so every change is auditable and race-safe.

| Capability | V1 (Confirmed Basic Scope) | V2 (Deferred Advanced Scope) |
|---|---|---|
| Stock location model | **One basic stock location per branch** *(confirm in §14)* | Multiple warehouses / godowns per branch |
| Stock quantity tracking | ✔ (`branch_inventory_balances`) | ✔ per warehouse |
| Stock in / stock out | ✔ (manual/purchase-in, sale-out, wastage) | ✔ cross-warehouse flows |
| Stock adjustments | ✔ (count correction with mandatory reason) | ✔ cycle-count approval workflows |
| Immutable stock movement ledger | ✔ (`stock_movements`, append-only + `SELECT ... FOR UPDATE`) | ✔ extended with warehouse & batch refs |
| Low-stock alerts | ✔ (`reorder_level` threshold → WS/in-app alert) | ✔ automated reorder suggestions |
| Concurrency handling | ✔ row locks + negative-stock guard | ✔ reservation/allocation locks |
| Batch & expiry tracking (FIFO/FEFO) | — | ✔ (`inventory_batches`) |
| Warehouse-to-warehouse transfers | — | ✔ (`warehouse_transfers`) |
| Advanced recipe costing & variance | — | ✔ multi-level sub-recipes, yield/waste variance, live food-cost % |

*Open check for V1:* Confirm whether **basic** flat PO receiving and **basic** 1-level order deduction remain in V1 or move to V1.5/V2.

---

## 8. Authentication V1 / V2 Boundary

| Feature | V1 (Confirmed / Proposed) | V2 (Deferred) | Technical / Security Notes |
|---|---|---|---|
| Password hashing | **V1** — Argon2id (`argon2-cffi`) | — | OWASP-recommended parameters |
| JWT access tokens | **V1** — 15 min TTL, `scope` claim | — | Short-lived; never in WS query strings |
| Refresh token rotation | **V1** — opaque CSPRNG, SHA-256 hash, reuse family revocation | — | `HttpOnly; Secure; SameSite=Lax` |
| **TOTP-based 2FA** | **V1 (Confirmed)** — RFC 6238 (`pyotp`), encrypted secret at rest | — | `otp_pending` short-lived (5 min) token before full session |
| **Single-use recovery codes** | **V1 (Confirmed)** — 8–10 codes generated on 2FA enable | — | **Store hashed (Argon2id/SHA-256 + salt)**; mark `used_at` atomically |
| Session revocation | **V1** — `token_version` + `user_sessions.revoked_at` + Redis invalidation | — | **Must also terminate active WebSockets fail-closed** |
| Passkeys / WebAuthn | — | **V2 (Confirmed)** | Avoids V1 ceremony/recovery complexity |
| Mandatory 2FA for `platform_admin` & `tenant_owner` | *Recommended (not yet confirmed)* | — | Reduces blast radius of compromised privileged accounts |

**Proposed V1 Schema Additions Needed (for future doc update):**
- Columns on `users`: `totp_secret_enc TEXT NULL`, `totp_enabled BOOL DEFAULT FALSE`, `totp_enabled_at TIMESTAMPTZ NULL`, `token_version INT DEFAULT 1`.
- New table: `user_recovery_codes` (`id UUID`, `user_id FK`, `code_hash TEXT`, `used_at TIMESTAMPTZ NULL`, `created_at`).

---

## 9. Multi-Tenant & Branch Architecture Recommendations

Confirmed hierarchy:

```
ZAYQON POS Platform (platform scope, tenant_id = NULL)
  └── Tenant / Restaurant Business (tenant_id UUID)
        ├── Branch 1 (branch_id UUID)
        ├── Branch 2 (branch_id UUID)
        └── Branch N (branch_id UUID)
```

- **Strict Scoping:** Every tenant-owned table requires `tenant_id`; every branch-specific table requires `branch_id`.
- **Server-Side Validation:** Never trust client-supplied `tenant_id` or `branch_id`; validate against authenticated `RequestContext` and `user_branch_assignments`.
- **Composite Foreign Keys:** Evaluate `UNIQUE (tenant_id, id)` + composite child FKs on all tenant-owned relationships to make cross-tenant FK links impossible at the DB level.
- **PostgreSQL RLS:** Evaluate `ENABLE / FORCE ROW LEVEL SECURITY` using `SET LOCAL app.current_tenant_id` with a dedicated non-superuser app role renamed to `zayqon_app` (`NOBYPASSRLS`).
- **No Automatic `RestaurantGroup`:** Do **not** include `restaurant_groups` / `restaurant_group_members` in automatic onboarding or core V1 queries. Keep it strictly out of V1 core (optional future enterprise add-on only if explicitly requested).

---

## 10. Payment Architecture Separation

Two **completely isolated** Razorpay flows (non-negotiable):

| Dimension | Flow 1: Restaurant Customer Payments | Flow 2: ZAYQON POS SaaS Subscriptions |
|---|---|---|
| **Who pays whom** | Customer → Restaurant (`tenant`) | Restaurant Owner → **ZAYQON POS Platform** |
| **Credentials** | Tenant's own Razorpay keys (AES-256-GCM encrypted in `razorpay_tenant_configs`) | Platform env secrets (`PLATFORM_RAZORPAY_*`) |
| **Webhook secret** | Per-tenant `webhook_secret_enc` | Platform `PLATFORM_RAZORPAY_WEBHOOK_SECRET` |
| **Webhook endpoint** | `POST /api/v1/webhooks/razorpay/tenant/{tenant_id}` | `POST /api/v1/webhooks/razorpay/platform` |
| **Transactions tables** | `payments`, `payment_transactions`, `refunds` | `subscription_invoices`, `subscription_payments` |
| **Reconciliation** | Restaurant order/shift settlement reports | ZAYQON POS SaaS billing & dunning reports |
| **Offline V1 rule** | **Online connectivity + server/gateway confirmation required** (never offline) | **Online only** |

---

## 11. Realtime and Synchronization Recommendations

Evaluate retaining the existing **transactional outbox → worker → Redis Pub/Sub → dedicated WebSocket service** architecture, enhanced with:

1. **Fail-Closed WS Session Check:** On WS connect (and periodically or on revocation broadcast), verify `token_version` / session active status against DB/Redis — not JWT signature alone. (Addresses the gap highlighted by the audit.)
2. **Proposed Offline Sync & Reconciliation Events** *(proposals only — NOT final approved API contracts)*:

| Proposed Event Name | Direction / Channel | Purpose |
|---|---|---|
| `order.sync.requested` | Device → API (or audit/worker internal) | Marks start of offline order batch sync |
| `order.sync.completed` | Outbox → `orders` / `device` | Confirms authoritative order created & reconciled |
| `order.sync.failed` | Outbox → `orders` / `device` / `notifications` | Alerts cashier/manager of rejected/conflicted offline order |
| `inventory.stock.updated` | Outbox → `inventory` | Updates connected POS/manager stock views (reduces staleness) |
| `branch.device.reconnected` | WS/API → `notifications` / `dashboard` | Signals branch terminal came back online and started syncing |

3. **Keep Mandatory REST Refresh on Reconnect:** Because Redis Pub/Sub does not replay missed messages, clients **must** refresh authoritative REST state upon reconnect.
4. **Backpressure Risk:** Batch syncing 50–200 offline orders on reconnect can spike DB locks on `order_sequences` and `branch_inventory_balances`. Mitigate with bounded sync batch size (e.g., 10 orders/batch) and rate-limited worker concurrency.

---

## 12. Impact Analysis for All 16 Existing Architecture Documents

*(No files have been modified. This table plans the exact updates needed once approved.)*

| # | Document | Current Documented Approach | Identified Gap | Required Change | Reason for Change | Dependencies | Technical Risks | Priority |
|---|---|---|---|---|---|---|---|---|
| 1 | `MASTER_ARCHITECTURE.md` | Draft name; offline `Q-02` open; basic MFA note; `restaurant_groups` listed | Wrong name; missing 5 confirmed decisions & V1/V2 split | Rename to ZAYQON POS; record 5 confirmed decisions; split Inventory/Auth V1 vs V2; add offline POS V1 overview | Align master source of truth | All other 15 docs | Drift if not updated first | **Mandatory** |
| 2 | `SYSTEM_COMPONENTS.md` | Always-online Next.js web container; no PWA/IndexedDB | No service worker, IndexedDB, or sync worker component | Add PWA/service worker + IndexedDB architecture, sync queue UX, and rename references | Support offline POS V1 | `MASTER_ARCHITECTURE.md` | Browser storage limits/eviction | **Mandatory** |
| 3 | `MODULE_SPECIFICATIONS.md` | 40 modules; `pos` lacks offline; `auth` lacks TOTP/recovery; `inventory`/`recipes` mixed; `restaurant_groups` in core | Scope mismatch vs confirmed V1/V2 decisions | Add Offline POS V1 spec in `pos`; add TOTP/recovery in `auth` (passkeys V2); split `inventory` V1/V2; defer `restaurant_groups` | Accurate module boundaries | `MASTER_ARCHITECTURE.md`, `DATABASE_SCHEMA.md` | Scope creep in V1 | **Mandatory** |
| 4 | `DATABASE_ERD.md` | 76 tables incl. `restaurant_groups`; no recovery codes, device/sync tables | Missing 2FA recovery codes, device registry, offline sync metadata | Add `user_recovery_codes`, `pos_devices` (if approved), `offline_sync_events`; move `restaurant_groups` & V2 inventory to V2 diagram | Visual alignment with schema | `DATABASE_SCHEMA.md` | ERD/schema mismatch | **Mandatory** |
| 5 | `DATABASE_SCHEMA.md` | 76 tables; `users` lacks TOTP/version cols; no recovery codes; no client UUID/sync fields on `orders` | Missing V1 auth 2FA & offline order sync columns | Add `totp_*`, `token_version` on `users`; `user_recovery_codes`; offline metadata (`client_created_at`, `sync_status`, `device_id`, `price_variance_paise`); mark V2 inventory tables clearly; flag PG 16 vs 18 | Required to persist V1 features safely | `MODULE_SPECIFICATIONS.md`, ADRs | Migration complexity & locking | **Mandatory** |
| 6 | `API_CONTRACTS.md` | 152 endpoints; no 2FA endpoints; no offline batch sync endpoints | Missing `/auth/2fa/*`, `/auth/recovery-codes/*`, `/pos/offline/sync` | Add TOTP setup/verify/disable/challenge, recovery code verify/regenerate, offline order sync & conflict endpoints, device endpoints (if approved) | Complete V1 API contract | `DATABASE_SCHEMA.md`, `ROLE_PERMISSION_MATRIX.md` | Idempotency/replay bugs if underspecified | **Mandatory** |
| 7 | `ROLE_PERMISSION_MATRIX.md` | 11 roles; no 2FA/device/sync-error permissions | Missing permissions for offline error resolution, 2FA management, device revoke | Add permissions (`offline.sync_resolve`, `devices.manage`, `auth.2fa_enforce` if approved); clarify optional `receptionist` role | Proper RBAC coverage | `API_CONTRACTS.md` | Unauthorized offline order overrides | **Recommended** |
| 8 | `BUSINESS_WORKFLOWS.md` | Online POS/QR/PO/reservation flows only | Missing offline POS sync, 2FA login/recovery, V1 basic stock flows | Add sequence/state diagrams for Offline Order → Sync → Variance/Failed, TOTP 2FA + Recovery login, and Basic Stock Ledger V1 | Operational clarity | `MODULE_SPECIFICATIONS.md`, `API_CONTRACTS.md` | Unhandled failure states during outage | **Mandatory** |
| 9 | `REALTIME_EVENT_SPECIFICATION.md` | 8 channels; JWT-only WS connect check; no sync events | No fail-closed WS revocation check; no sync/device events | Add fail-closed `token_version`/session check on WS connect & revoke; evaluate 5 proposed sync events | Security & reconnect UX | `SECURITY_ARCHITECTURE.md`, `SYSTEM_COMPONENTS.md` | Reconnect storm / stale stock | **Recommended** |
| 10 | `RAZORPAY_INTEGRATION_SPEC.md` | Dual tenant vs platform Razorpay | Needs explicit offline rule & branding rename | Rename to ZAYQON POS; explicitly state online Razorpay requires live connectivity + gateway confirmation (blocked offline) | Prevent false offline payment assumptions | `BUSINESS_WORKFLOWS.md` | Unconfirmed offline payment disputes | **Mandatory** |
| 11 | `SECURITY_ARCHITECTURE.md` | Argon2id + JWT + RLS; no TOTP/recovery/IndexedDB threat model | Missing 2FA secret encryption, recovery code hashing, offline IndexedDB threat model | Add TOTP encryption, hashed single-use recovery codes, offline device threats, fail-closed WS revocation, AGPL clean-room note | Close critical security gaps | `AUTH` V1, `OFFLINE` V1 | Theft/compromise of offline device | **Mandatory** |
| 12 | `DEPLOYMENT_ARCHITECTURE.md` | Old draft name, DB role names, PG 16 | Branding mismatch; PG 16 vs 18 & Redis 7.2 vs Valkey unconfirmed | Rename service/role/network names to `zayqon_*`; flag PG version & Redis/Valkey decision; note PWA static cache headers | Production hygiene | `THIRD_PARTY_LICENSE_INVENTORY.md`, ADRs | Service-worker caching stale app shell | **Recommended** |
| 13 | `MODULE_DEPENDENCY_MAP.md` | 40 modules in DAG incl. `restaurant_groups` | V1/V2 boundaries not marked; `offline_sync` integration missing | Tag V1 vs V2 modules; document `pos` offline sync ↔ `orders` ↔ `inventory` contract; keep `payments` ↔ `subscriptions` forbidden | Prevent circular/unwanted V1 deps | `MODULE_SPECIFICATIONS.md` | Tight coupling of V2 features | **Recommended** |
| 14 | `TESTING_STRATEGY.md` | Unit/integration/RLS/concurrency/E2E | Missing offline PWA/sync, TOTP/recovery, WS revocation tests | Add tests for IndexedDB queue, backoff retry, idempotent batch sync, price variance, 2FA/recovery reuse, WS disconnect on revoke | Verify critical V1 behaviors | `BUSINESS_WORKFLOWS.md`, `SECURITY_ARCHITECTURE.md` | Silent data loss during outage recovery | **Mandatory** |
| 15 | `THIRD_PARTY_LICENSE_INVENTORY.md` | Lists Satisfecho AGPL boundary + Redis/psycopg flags | Missing PWA/IndexedDB library review (e.g., `idb`, `workbox`, `pyotp`) & closed-source legal options | Add `pyotp` (MIT), `idb`/Workbox (ISC/MIT) candidates; document 3 legal paths (clean-room w/ counsel, commercial license, AGPL); keep legal-review flag | Commercial compliance | `ARCHITECTURE_DECISIONS.md` | Accidental GPL/AGPL/SSPL inclusion | **Mandatory** |
| 16 | `ARCHITECTURE_DECISIONS.md` | 10 ADRs (`ADR-001`–`ADR-010`) | Missing ADRs for confirmed decisions (Offline V1, Auth 2FA V1/Passkeys V2, Inventory V1/V2, No auto RestaurantGroup) | Add `ADR-011`–`ADR-014`; update `ADR-003` & `ADR-008` status; rename product to ZAYQON POS | Traceable governance | All docs above | Undocumented architectural drift | **Mandatory** |

---

## 13. Legal and Licensing Risk Assessment (AGPL-3.0)

> **Disclaimer:** This section is technical risk documentation, **not legal advice**. The proposed approach is **not legally approved** and must be reviewed by qualified IP / open-source legal counsel before implementation begins.

### 13.1 Core Legal Facts
- **ZAYQON POS** is planned as a **commercial, closed-source SaaS** platform.
- **Satisfecho POS** (`C:\Users\aksha\Desktop\CafeOS-Base`, v2.3.172) is licensed under **AGPL-3.0**. Under AGPL-3.0 Section 13, modified or derived software made available over a network triggers copyleft obligations to offer the complete corresponding source code under AGPL-3.0.

### 13.2 Strict Prohibitions
- **Do NOT** copy, modify, translate, port, or adapt Satisfecho POS source code (`.py`, `.ts`, `.html`, `.scss`, `.sql`).
- **Do NOT** copy Satisfecho's UI layouts/styles, SVG/image assets, documentation, marketing copy, translations, seed data, or test suites.
- **Do NOT** remove license headers or disguise code reuse.
- **Do NOT** assume that switching frameworks (Angular → Next.js) or redesigning the UI makes copied/derived code legally safe.

### 13.3 Functional Requirements vs. Protected Implementation
| Layer | Status | Notes |
|---|---|---|
| **General functional concepts** (e.g., POS order states, QR table ordering, TOTP 2FA, stock movement ledger, dual billing) | Independently implementable concepts | Standard industry functionality; still require independent design and original expression. |
| **Protected implementation** (specific code, schema scripts, exact API structures, UI templates, tests, copy) | **Prohibited for closed-source reuse** | Covered by copyright & AGPL-3.0. |

### 13.4 Viable Legal Paths (Require Qualified Legal Review)
1. **Clean-Room Independent Implementation** *(must be vetted by legal counsel)*: Separate requirements specification from developers who have **not** viewed AGPL-3.0 source code; write 100% original code, schema, UI, and tests using permissive dependencies (MIT/Apache-2.0/BSD).
2. **Obtain a Separate Commercial License:** Negotiate a proprietary/commercial license directly from the Satisfecho POS copyright holder(s), if offered.
3. **Comply with AGPL-3.0:** Release ZAYQON POS source code under AGPL-3.0 (conflicts with the current closed-source business goal).

---

## 14. Unresolved Decisions (Open Questions)

Recommendations are provided below but are **not confirmed decisions**:

| ID | Unresolved Decision | Recommendation | Risk if Unresolved |
|---|---|---|---|
| **OD-01** | **Offline sync conflict resolution** (e.g., price/tax changed or item 86'd while offline) | Accept offline cash order into DB as `reconciliation_required`, preserve printed snapshot, record variance, alert manager; never silently delete. | Lost revenue or silently altered customer receipts. |
| **OD-02** | **Offline device registration & branch authorization** | Register each offline-capable POS terminal (`pos_devices`) bound to `(tenant_id, branch_id)` with revocable device token and manager approval. | Unauthorized/stolen device creating spoofed offline orders. |
| **OD-03** | **Offline cash recording & online payment confirmation** | Allow cash offline with shift reconciliation tag; strictly block online Razorpay checkout offline and require live server + gateway confirmation. | Unsettled orders or fake "paid online" claims. |
| **OD-04** | **One basic stock location per branch in V1?** | **Yes** — one logical stock location per branch in V1; multi-warehouse deferred to V2. | Over-engineered V1 inventory schema. |
| **OD-05** | **Mandatory 2FA for `platform_admin` & `tenant_owner`?** | **Yes** (enforce after grace period on login); optional for floor staff unless tenant enables. | High-impact account takeover risk. |
| **OD-06** | **GST, HSN, and SAC requirements (India)** | Confirm CGST/SGST/IGST split, composition scheme, HSN/SAC codes, FY sequential invoice numbering, and e-invoicing thresholds with CA/tax advisor. | Regulatory non-compliance on tax invoices. |
| **OD-07** | **Thermal printing architecture** | Evaluate browser WebUSB/WebSerial/network bridge vs. lightweight local print-agent polling queue for ESC/POS printers. | POS unusable with standard receipt/KOT printers. |
| **OD-08** | **Subscription grace period** | Recommend 7-day `past_due` grace (full access + banner) → read-only mode (no new orders) → suspension; exempt data export. | Sudden lockout of paying restaurants during card failures. |
| **OD-09** | **Notification provider** | Choose transactional email (SES/Resend/SMTP) + SMS/WhatsApp provider (MSG91/Twilio/Meta Cloud API) with abstract adapter. | Delayed OTP/reset/reservation/waitlist alerts. |
| **OD-10** | **Data retention & privacy (incl. DPDP Act)** | Define retention windows (tax invoices, audit logs, customer PII anonymization/deletion, consent logs). | Legal/privacy non-compliance. |
| **OD-11** | **PostgreSQL 16 vs. 18 & SQLAlchemy driver** | Confirm PG 16 vs. 18 and prefer `asyncpg` (Apache-2.0) over `psycopg` (LGPL-3.0) for permissive licensing. | Driver licensing & infra version mismatch. |
| **OD-12** | **Redis 7.2 (BSD-3) vs. Valkey (BSD-3)** | Pin Redis 7.2.x or adopt Valkey 8.x to avoid Redis 7.4+ RSALv2/SSPLv1 terms. | Commercial license risk. |
| **OD-13** | **Clean-room legal sign-off** | Engage qualified IP/OSS counsel to validate clean-room isolation controls before coding starts. | AGPL-3.0 contamination / legal exposure. |

---

## 15. Recommended Next Steps (After Approval)

1. **Human Review:** Approve or amend the recommendations in Sections 6–11 and resolve Open Decisions `OD-01`–`OD-13`.
2. **Legal Gate:** Obtain qualified legal guidance on the AGPL-3.0 clean-room boundary (`OD-13`).
3. **Architecture Doc Revision Pass (Documentation Only):** Update all 16 documents under `docs/architecture/` in a single coordinated pass: rename to **ZAYQON POS**, apply all 5 confirmed decisions, add V1/V2 boundaries, update schema/ERD/API/security/tests/ADRs.
4. **Final Architecture Sign-Off:** Re-review updated docs before authorizing any scaffolding, package installation, or code generation.

---

## 16. Final Approval Checklist

- [ ] Product name **ZAYQON POS** confirmed for updating all 16 existing docs
- [ ] **Offline POS V1** proposal (§6) approved (including cash-only offline & stale warnings)
- [ ] **Basic Inventory V1 / V2** boundary (§7) approved (single location/branch + immutable ledger)
- [ ] **Authentication V1 / V2** boundary (§8) approved (TOTP + hashed recovery codes V1; passkeys V2)
- [ ] **Multi-tenancy** (`One Tenant → Multiple Branches`, no auto `RestaurantGroup`) confirmed (§9)
- [ ] **Dual Razorpay isolation** & online-only gateway rule confirmed (§10)
- [ ] **Realtime / sync event proposals** & fail-closed WS revocation reviewed (§11)
- [ ] Open Decisions `OD-01`–`OD-13` assigned owners / resolved (§14)
- [ ] **AGPL-3.0 legal review** scheduled / acknowledged (§13)
- [ ] Explicit approval granted to proceed to updating the 16 documents under `docs/architecture/`
