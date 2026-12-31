# ZAYQON POS — Satisfecho POS Source Code Audit

> **Product Name:** **ZAYQON POS** *(note: prior drafts in `docs/architecture/` erroneously used "CafeOS")*  
> **Audit Date:** 2026-12-31  
> **Audit Mode:** Read-only source-code inspection. Zero application code generated. Zero existing architecture docs modified.  
> **Inspection Result:** **YES — Actual Satisfecho POS source code was located and directly inspected.**

---

## 1. Repository Verification Details

| Field | Verified Value |
|---|---|
| **Local Path** | `C:\Users\aksha\Desktop\CafeOS-Base` |
| **Git Remote (`origin`)** | `https://github.com/satisfecho/pos.git` |
| **Branch** | `master` |
| **HEAD Commit** | `7b80fc295b53fb70eb0340422fce1044d5c3428d` (*"Merge development: release through 2.3.172"*) |
| **Declared Version** | `2.3.172` (verified in `front/package.json`) |
| **Licence** | **GNU Affero General Public License v3.0 (AGPL-3.0)** (verified in `LICENSE`, lines 1–15) |
| **Modifications Made** | None (strictly read-only inspection). |

Recent commit history verified via `git log -n 5 --oneline`:
- `7b80fc295` Merge development: release through 2.3.172
- `3f97eac90` Archive #705 after tester PASS on extra-locale use-case and buyer-guide translations
- `3ba743e0f` Close #705 after tester PASS on extra-locale use-case and buyer-guide translations
- `15f52d9aa` Translate use-case and buyer-guide marketing copy for remaining UI languages
- `f47ea5664` Plan FEAT task for #705 extra-locale use-case and buyer-guide translations

---

## 2. Actual Folder & Module Structure

Top-level layout of `C:\Users\aksha\Desktop\CafeOS-Base`:
- `back/` — FastAPI backend, SQLModel ORM, raw SQL migrations, seeds, scripts, tests, `livekit_reservation_agent/`
- `front/` — Angular 22 SSR application (`49` directories under `front/src/app/`)
- `ws-bridge/` — Dedicated WebSocket bridge service (`main.py`, `jwt_access.py`, `log_redact.py`, `secret_key.py`, tests)
- `haproxy/` — HAProxy 2.8 edge proxy configs (`haproxy.cfg`, prod override)
- `certbot/`, `certs/`, `config/`, `docs/`, `scripts/`, `test/`, `agents2/`
- `docker-compose.yml`, `docker-compose.dev.yml`, `docker-compose.prod.yml`

### Backend Structure (`back/app/`)
- **Flat layout**, **NOT** modular `modules/<domain>/{models,schemas,router,service,repository}` folders.
- **`169` Python files** directly inside `back/app/` plus subdirectories: `delivery_adapters/`, `seeds/`, `social_adapters/`.
- **`back/app/main.py`** is **`9,503` lines** and contains app setup, middleware, inline handlers, and **`55` `app.include_router(...)` mounts** pointing to extracted `*_routes.py` files (e.g., `auth_routes.py`, `catalog_routes.py`, `table_routes.py`, `floor_routes.py`, `inventory_routes.py`, `providers_routes.py`, `provider_portal_routes.py`, `courier_routes.py`, `reports_routes.py`, `platform_routes.py`, `saas_routes.py`, `attendance_routes.py`, `staff_contract_routes.py`, `delivery_integration_routes.py`, `loyalty_routes.py`, `promo_routes.py`, `print_routes.py`, `mcp_routes.py`, `webauthn_routes.py`, `service_run_routes.py`, `newsletter_routes.py`, `careers_routes.py`, `social_routes.py`, `feature_digest_routes.py`, `signup_congrats_routes.py`, `platform_activation_routes.py`).

### Frontend Structure (`front/src/app/`)
- **Angular 22** (`22.3.4`), `49` feature directories including:
  - Staff/Operations: `dashboard`, `orders`, `kitchen-display`, `customer-display`, `tables`, `reservations`, `inventory`, `catalog`, `catalog-inventory-hub`, `products`, `customers`, `reports`, `delivery`, `courier`, `working-plan`, `my-shift`, `staff-contracts`, `settings`, `users`, `guest-feedback`, `account`, `auth`
  - Public/Guest: `menu`, `public-menu`, `storefront`, `book`, `reservation-view`, `orders-public`, `waitlist-public`, `feedback-public`, `loyalty-public`, `careers-public`
  - Platform / Portals / Marketing: `platform`, `provider`, `landing`, `features`, `pricing`, `about`, `news`, `talk`, `legal`, `user-manual`, `seo`, `translations`
- Interceptors: `accept-language.interceptor.ts`, `ssr-api.interceptor.ts`.

---

## 3. Actual Technology Stack (Verified from Source)

| Layer | Satisfecho POS (Verified) | Evidence File |
|---|---|---|
| Frontend | **Angular `22.3.4` + `@angular/ssr` `22.3.2` + TypeScript `6.0.3` + `ag-grid-angular` `37.0.0` + `@ngx-translate/core` `18.1.0`** | `front/package.json` |
| Backend | **FastAPI `>=0.168.5` + Uvicorn + SQLModel `>=0.0.50`** | `back/requirements.txt` |
| DB Driver | **Sync `psycopg[binary]>=3.3.10` (LGPL-3.0)** via SQLAlchemy `QueuePool` | `back/requirements.txt`, `back/app/db.py` |
| Database | **PostgreSQL 18 (`postgres:18-alpine3.23`)** | `docker-compose.yml` |
| Migrations | **183 custom SQL migration files** (186 files total incl. 3 `.md` guides) — **NO Alembic** | `back/migrations/` |
| Cache / PubSub | **Redis 7 (`redis:7-alpine`, `redis>=8.2.1`)** | `docker-compose.yml`, `back/requirements.txt` |
| WebSockets | **Separate `ws-bridge` FastAPI/ASGI service** on port `8021` | `ws-bridge/main.py`, `docker-compose.yml` |
| Edge Proxy | **HAProxy 2.8 (`haproxy:2.8-alpine`)** | `docker-compose.yml` |
| Auth | **`bcrypt`, `python-jose[cryptography]`, `pyotp` (TOTP), `webauthn>=3.0.1` (passkeys)** | `back/requirements.txt`, `back/app/security.py` |
| Rate Limiting | **`slowapi` (Redis backend)** + per-user key helper | `back/requirements.txt`, `back/app/security.py` |
| Payments | **Stripe (`stripe>=17.2.0`)** + **Revolut Merchant API (`guest_payment_webhooks.py`)** | `back/requirements.txt`, `back/app/guest_payment_webhooks.py` |
| Exports / Files | `Pillow`, `reportlab` (PDF), `openpyxl` (Excel) | `back/requirements.txt` |
| Testing | `pytest`, `httpx`, Angular Karma/Jasmine, extensive `puppeteer-core` Node scripts | `back/requirements.txt`, `front/package.json` |

---

## 4. Database Architecture (Verified)

- **ORM:** `SQLModel` (`back/app/models.py`, `3,772` lines; `back/app/inventory_models.py`, `805+` lines).
- **Primary Keys:** **Integer `id: int | None = Field(default=None, primary_key=True)`** (e.g., `Tenant` in `back/app/models.py:89`), **NOT UUIDs**.
- **Tenant Scoping:** Application-level via `TenantMixin` (`back/app/models.py:878`) and `_tenant_id_ctx = ContextVar("tenant_id")` (`back/app/security.py:19`).
- **PostgreSQL RLS:** **NONE FOUND.** Searching all `back/migrations/*.sql` for `ROW LEVEL SECURITY` and `CREATE POLICY` returned zero matches.
- **Transactional Outbox:** **NONE FOUND.** Searching all `back/migrations/*.sql` for `outbox` returned zero matches.
- **Connection Pooling:** Explicit `QueuePool` (`pool_size`, `max_overflow`, `pool_pre_ping=True`, `pool_timeout`, `pool_recycle`) plus `pool_under_pressure()` and `release_db_session()` (`back/app/db.py:8-66`).
- **Core Verified Models:**
  - `back/app/models.py` (`table=True`): `Tax`, `Tenant`, `RegisterPageVisit`, `User`, `UserOtpRecoveryCode`, `UserWebAuthnCredential`, `PasswordResetToken`, `RefreshTokenFamily`, `Customer`, `CustomerOtpRecoveryCode`, `LoginEvent`, `KitchenStation`, `ServiceRunFlow`, `ServiceRunStep`, `TableServiceStepEvent`, `Product`, `ProductQuestion`, `Provider`, `ProductCatalog`, `ProviderProduct`, `TenantProduct`, `Floor`, `TableGroup`, `Table`, `Shift`, `WorkSession`, `WorkSessionBreak`, `WorkSessionAdjustment`, `Reservation`, `SmsMarketingContact`, `WaitingListEntry`, `GuestFeedback`, `CareerApplication`, `CareerEmailChallenge`, `PricePromotion`, `LoyaltyProgram`, `LoyaltyMembership`, `LoyaltyAppleDevice`, `LoyaltyLedgerEntry`, `BillingCustomer`, `RestaurantGroup`, `RestaurantGroupMember`, `BranchHubFulfillment`, `FiscalInvoice`, `TseTransaction`, `Order`, `OrderPayment`, `OrderPaymentItem`, `OrderChangeEvent`, `TenantActivityEvent`, `OfflineOrderIdempotency`, `ReservationCreateIdempotency`, `OrderItem`, `I18nText`, `StaffContract`, `StaffContractTemplate`, `StaffContractTemplatePreset`, `OpeningHoursBaselineSchedule`, `OpeningHoursDateOverride`, `DeliveryMarketplaceIntegration`, `DeliveryCatalogMapping`, `DeliveryIntegrationEventLog`, `SocialOauthState`, `SocialConnection`, `SocialPost`, `SocialPostTarget`, `PrintAgent`, `PrintJob`, `NewsletterCampaign`, `NewsletterRecipient`, `PlatformMailSettings`, `PlatformActivationSettings`, `PlatformTenantActivationEvent`, `PlatformFeatureDigestCampaign`, `PlatformFeatureDigestRecipient`, `PlatformSignupCongratsSettings`, `PlatformSignupCongratsTemplate`, `PlatformSignupCongratsLog`, `PlatformSupportContact`, `TenantMcpKey`, `TenantMcpAudit`.
  - `back/app/inventory_models.py` (`table=True`): `Warehouse`, `WarehouseStock`, `InventoryItem`, `InventoryBatch`, `ProductRecipe`, `Supplier`, `PurchaseOrder`, `PurchaseOrderItem`, `WarehouseTransfer`, `WarehouseTransferItem`, `InventoryTransaction`.
- **Total verified `table=True` classes across those two files:** **92 tables** (`81` in `models.py` + `11` in `inventory_models.py`).
- **Notable Satisfecho design difference:** **Single `Tenant` per branch/venue**, grouped via `RestaurantGroup` + `RestaurantGroupMember` + `BranchHubFulfillment` (rather than `Tenant → Branch` hierarchy inside one tenant).
- **Monetary values:** `*_cents` (e.g., `SAAS_PLAN_PRICE_CENTS` in `docker-compose.yml`, `_finalize_menu_order_line_price_cents` imported in `back/app/main.py`).

---

## 5. API & Backend Architecture

- Mounted behind HAProxy at `ROOT_PATH=/api` (`docker-compose.yml:27`), **NO `/api/v1` version prefix**.
- Mix of monolithic handlers inside `back/app/main.py` (`9,503` lines) and `55` included routers.
- Internal service endpoints called by `ws-bridge`:
  - `GET {API_URL}/internal/validate-table/{table_token}` (`ws-bridge/main.py:114`)
  - `POST {API_URL}/internal/validate-staff-ws` (`ws-bridge/main.py:143`)
- Guest payment webhooks (`back/app/guest_payment_webhooks.py`) are explicitly separated from platform SaaS webhook (`POST /saas/webhook`, referenced in docstring of `guest_payment_webhooks.py:3` and `back/app/saas_billing.py:4`).
- `SAAS_EXEMPT_PREFIXES` (`back/app/saas_billing.py:35-60`) exempts `/health`, `/token`, `/refresh`, `/saas`, `/public`, `/menu`, `/book`, `/waitlist`, `/platform`, `/provider`, `/courier`, `/print-agent`, `/mcp`, etc. from the SaaS paywall.

---

## 6. Authentication & Permissions

- **Authentication (`back/app/security.py`):**
  - `bcrypt` password hashing (`get_password_hash`, `verify_password`).
  - Passkey-only sentinel prefix `!webauthn!` (`UNUSABLE_PASSWORD_PREFIX`).
  - Short-lived JWT access tokens (`15 min`, `type="access"`), `otp_pending` (`5 min`), and customer OTP pending tokens.
  - Refresh token rotation family model: `RefreshTokenFamily` (`back/app/models.py:611`).
  - Session revocation checked via `token_version` (also verified by `ws-bridge` via `/internal/validate-staff-ws`).
  - Full **TOTP 2FA (`pyotp`)**, **OTP recovery codes** (`UserOtpRecoveryCode`, `CustomerOtpRecoveryCode`), and **WebAuthn/Passkeys** (`UserWebAuthnCredential`).
  - Distinct JWT principals: staff (`tenant_id`), provider (`provider_id`), platform operator (`is_platform_operator`), customer.
- **RBAC (`back/app/permissions.py` & `back/app/models.py:76`):**
  - **10 roles** in `UserRole` enum: `owner`, `admin`, `kitchen`, `bartender`, `waiter`, `receptionist`, `accountant`, `courier`, `provider`, `platform_operator`.
  - **Static `ROLE_PERMISSIONS` dictionary** mapping `UserRole → set[Permission]` (not DB-stored dynamic custom roles).
  - **32+ granular permissions** formatted `<module>:<action>` (colon-separated, e.g., `order:mark_paid`, `settings:billing`, `loyalty:redeem`, `staff_contract:manage`).
  - Tenant-configurable unmark-paid policy via `UNMARK_PAID_CANDIDATE_ROLES` / `normalize_unmark_paid_roles()` (`back/app/permissions.py:249-256`).
  - `UserRole.courier` and `UserRole.platform_operator` have empty sets in `ROLE_PERMISSIONS` and rely on dedicated portal routes.

---

## 7. Important Business Workflows (Verified)

1. **Order Lifecycle (`OrderStatus`, `back/app/models.py:48-57`):**
   `pending`, `preparing`, `ready`, `out_for_delivery`, `partially_delivered`, `paid`, `completed`, `cancelled`.
2. **Order Channels (`OrderChannel`, `back/app/models.py:59-65`):**
   `table`, `satisfecho_delivery`, `marketplace` (Glovo/Uber).
3. **Course Pacing / Service Runs:** `ServiceRunFlow`, `ServiceRunStep`, `TableServiceStepEvent` (`back/app/models.py:911-967`) — richer than our original KDS spec.
4. **Offline Order Idempotency:** `OfflineOrderIdempotency` (`back/app/models.py:1924`) & `offline_order_service.py` — **real offline order support exists**.
5. **Reservation Idempotency:** `ReservationCreateIdempotency` (`back/app/models.py:1942`).
6. **Multi-Warehouse Inventory & Batches:** `Warehouse`, `WarehouseStock`, `InventoryBatch`, `WarehouseTransfer`, `ProductRecipe`, `PurchaseOrder`, `InventoryTransaction` (`back/app/inventory_models.py`).
7. **Dual Payment Isolation:**
   - Guest order payments: per-tenant **Stripe** & **Revolut** (`back/app/guest_payment_webhooks.py`, `back/app/order_payment_service.py`).
   - SaaS platform paywall: `back/app/saas_billing.py` (`SAAS_STATUS_*`: `none`, `trialing`, `active`, `canceled`, `past_due`, `grandfathered`; `POST /saas/webhook`).
8. **Fiscal Compliance:** Spain VeriFactu via Fiskaly SIGN ES (`back/app/fiscal_providers.py`, `FiscalInvoice`) and German TSE (`TseTransaction`, `dsfinvk_export_stub` imported in `back/app/main.py`).
9. **Printing:** LAN print agent polling model (`PrintAgent`, `PrintJob` in `back/app/models.py:3422-3474`).

---

## 8. Real-Time Architecture (Verified)

- Implemented in **`ws-bridge/main.py`** (`554` lines), a dedicated FastAPI/ASGI service on port `8021`.
- Subscribes to **Redis Pub/Sub** pattern channels (`ws-bridge/main.py:173`):
  - `orders:table:*` (customer table sessions)
  - `orders:tenant:*` (staff orders)
  - `reservations:tenant:*` (staff reservations)
- Validates staff JWTs against shared `SECRET_KEY` (`payload_is_completed_staff_access`) **AND** confirms `token_version` / active session via HTTP callback to `pos-back` (`/internal/validate-staff-ws`), failing closed if unreachable (`ws-bridge/main.py:140-156`).
- Redacts query/path credentials from Uvicorn HTTP and WebSocket logs via `_UvicornCredentialRedactFilter` (`ws-bridge/main.py:56-85`).
- Refuses boot in production with placeholder `CHANGE_THIS_IN_PRODUCTION` `SECRET_KEY` (`ws-bridge/main.py:92-108`).
- **Key difference vs. our docs:** No transactional outbox table, no separate `kds`/`bds`/`waiter`/`inventory`/`guest_session` Redis channel taxonomy — broadcasts are coarse (`orders:tenant:*`, `reservations:tenant:*`, `orders:table:*`).

---

## 9. Existing Implementation Status (Verified vs. Stubbed/Partial)

| Capability | Status in Satisfecho Source | Evidence |
|---|---|---|
| Core POS, Orders, Tables, Floors, Table Groups | **Implemented** | `models.py`, `table_routes.py`, `floor_routes.py`, `main.py` |
| KDS / BDS / Kitchen Stations / Course Pacing | **Implemented** | `KitchenStation`, `ServiceRunFlow`, `kitchen_sla.py`, `kitchen-display/` |
| QR Table Menu & Guest Ordering | **Implemented** | `public_menu_routes.py`, `public_tenant_routes.py`, `menu/`, `public-menu/` |
| Stripe & Revolut Guest Payments + Webhooks | **Implemented** | `guest_payment_webhooks.py`, `order_payment_service.py` |
| SaaS Billing Paywall (Stripe) | **Implemented** | `saas_billing.py`, `saas_routes.py` |
| Multi-Warehouse Inventory, Batches, Recipes, POs, Transfers | **Implemented** | `inventory_models.py`, `inventory_routes.py`, `inventory_service.py` |
| Supplier / Provider Portal | **Implemented** | `providers_routes.py`, `provider_portal_routes.py`, `provider/` |
| Reservations, Waiting List, Guest Feedback | **Implemented** | `Reservation`, `WaitingListEntry`, `GuestFeedback` |
| Auth: bcrypt, TOTP 2FA, Recovery Codes, WebAuthn/Passkeys, Refresh Families | **Implemented** | `security.py`, `auth_routes.py`, `webauthn_routes.py` |
| Loyalty Program + Apple Wallet + Price Promotions | **Implemented** | `loyalty_routes.py`, `promo_routes.py`, `LoyaltyAppleDevice` |
| Staff Contracts, Shifts, Clock QR, Working Plan | **Implemented** | `staff_contract_routes.py`, `schedule_routes.py`, `attendance_routes.py` |
| Offline Order Idempotency | **Implemented** | `OfflineOrderIdempotency`, `offline_order_service.py` |
| LAN Print Agent Queue | **Implemented** | `PrintAgent`, `PrintJob`, `print_routes.py` |
| MCP Integration Keys & Audit | **Implemented** | `TenantMcpKey`, `TenantMcpAudit`, `mcp_routes.py` |
| Third-Party Delivery Marketplaces (Glovo/Uber) | **Partial / Stub Adapter present** | `delivery_adapters/stub.py` (`StubDeliveryAdapter`), `delivery_adapters/base.py` |
| German TSE DSFinV-K Export | **Stub** (`dsfinvk_export_stub`) | Imported in `back/app/main.py:163` |
| Spain VeriFactu (Fiskaly SIGN ES) | **Implemented incl. mock mode** | `back/app/fiscal_providers.py` (`PROVIDER_MOCK`, `PROVIDER_FISKALY_SIGN_ES`) |
| Razorpay | **Not present** | Satisfecho uses Stripe & Revolut only |
| PostgreSQL RLS / Transactional Outbox / Alembic | **Not present** | Verified zero matches in `back/migrations/*.sql` |

---

## 10. Comparison With Our 16 Existing Architecture Documents (`docs/architecture/`)

| Aspect | Our 16 Docs (Currently "CafeOS") | Actual Satisfecho POS Source | Classification |
|---|---|---|---|
| **Product Name** | `CafeOS` | Satisfecho POS | **Needs Rename → `ZAYQON POS`** |
| **Frontend Stack** | Next.js + React + TypeScript | Angular 22 + SSR + AG Grid | **Intentional divergence** (approved stack for ZAYQON POS) |
| **Backend Layout** | 40 strict `modules/<domain>/` folders | Flat `back/app/` (169 `.py` files, 9,503-line `main.py`, 55 routers) | **Intentional improvement** (ZAYQON POS modular monolith) |
| **ORM & DB Driver** | SQLAlchemy 2.x (async/sync TBD) | SQLModel (sync `psycopg` LGPL-3.0) | **Differs** (ZAYQON POS keeps approved SQLAlchemy + review driver) |
| **PostgreSQL Version** | PostgreSQL 16 | PostgreSQL 18 (`postgres:18-alpine3.23`) | **Differs** (verify PG version target for ZAYQON POS) |
| **Migrations** | Alembic | 183 raw SQL files (`back/migrations/`) | **Intentional improvement** |
| **Multi-Tenancy Model** | `Tenant → Branch` inside 1 tenant | `Tenant` per venue + `RestaurantGroup` + `BranchHubFulfillment` | **Assumed without source check** — decide explicitly for ZAYQON POS |
| **Primary Keys** | UUIDs | Integer PKs (`id: int`) | **Intentional improvement** for ZAYQON POS |
| **Database RLS & Outbox** | `FORCE RLS` + `outbox_events` | Neither exists in Satisfecho | **Assumed / net-new ZAYQON POS design** |
| **API Prefix** | `/api/v1` | `/api` (no version) | **Intentional improvement** |
| **Edge Proxy** | Nginx | HAProxy 2.8 | **Approved ZAYQON POS stack choice** |
| **Payments** | Razorpay (tenant vs platform) | Stripe + Revolut (tenant vs platform) | **Approved ZAYQON POS requirement** (isolated pattern matches!) |
| **Auth Extras** | Basic Argon2id + JWT + refresh | Also has **TOTP 2FA**, **Recovery Codes**, **WebAuthn/Passkeys**, `token_version` WS check | **Missing from our docs** — evaluate for ZAYQON POS |
| **Roles & Permissions** | 11 roles, dynamic DB roles, `.` separator | 10 enum roles, static dict, `:` separator (includes `receptionist`, `provider`) | **Differs** — reconcile `receptionist` / `provider` |
| **Real-Time Channels** | 8 fine-grained channels | 3 coarse channels (`orders:table:*`, `orders:tenant:*`, `reservations:tenant:*`) | **Assumed / enhanced in ZAYQON POS** |
| **Offline Orders** | Marked "Needs Confirmation (Q-02)" | Implemented (`OfflineOrderIdempotency`) | **Verified feature gap in our docs** |
| **Loyalty, Promos, Course Pacing, Print Agent, Staff Contracts, Guest Feedback** | Omitted or minimal | All implemented in Satisfecho | **Missing from our docs** — confirm scope for ZAYQON POS |
| **Inventory Model** | Branch-level single balance | Multi-warehouse (`Warehouse`, `WarehouseStock`, `InventoryBatch`, `WarehouseTransfer`) | **Simpler in our docs** — confirm if batches/transfers needed |
| **Dual Billing Isolation** | Separate tenant vs platform modules | Separate `guest_payment_webhooks.py` vs `saas_billing.py` | **Matches actual architecture pattern** |

*(Note: All 16 files under `docs/architecture/` remain unmodified pending your approval.)*

---

## 11. AGPL-3.0 Reuse Restrictions & Legal Boundary

> **Important:** I am an AI software architect, not a lawyer. **Do NOT treat any clean-room strategy as legally approved until reviewed by qualified legal counsel.**

Satisfecho POS is licensed under **AGPL-3.0** (`LICENSE`). For a **commercial closed-source** product (**ZAYQON POS**):

| Category | Examples | Reuse Status |
|---|---|---|
| **General functional requirements & industry concepts** | Order statuses, KDS/BDS workflows, QR ordering, split payments, inventory ledger, dual SaaS vs. tenant billing | Generally uncopyrightable ideas/workflows; must be independently designed and implemented. **Flagged for legal review.** |
| **Architecture observations** | High-level observations (e.g., separate WS bridge, Redis Pub/Sub, separate webhook routes) | Must NOT reproduce Satisfecho's code structure, naming, or implementation verbatim. |
| **Copyright-protected source code & materials** | All `.py`, `.ts`, `.html`, `.scss`, `.sql` files, `AGENTS.md`, UI designs, SVGs, seed assets, marketing copy, translations, tests | **STRICTLY PROHIBITED** for closed-source reuse/copying/adaptation/translation under AGPL-3.0. |
| **Third-party dependencies inside Satisfecho** | `psycopg` (LGPL-3.0), `python-jose` (MIT), `redis` (check 7.4+ RSALv2/SSPLv1!), `ag-grid-community` (MIT) vs `ag-grid-enterprise` (commercial) | Must be independently vetted and sourced directly for ZAYQON POS. |

---

## 12. Required Corrections for ZAYQON POS (Pending Approval)

Before writing any code or revising `docs/architecture/`:
1. **Rename every reference** from `CafeOS` to **`ZAYQON POS`** across all 16 architecture documents.
2. **Decide multi-tenancy structure:** Keep `Tenant → Branch` (our docs) or adopt `Tenant per venue + RestaurantGroup` (Satisfecho pattern).
3. **Decide missing Satisfecho functional parity items:**
   - Offline order idempotency (`Q-02`)
   - Course pacing / service runs (`ServiceRunFlow`)
   - TOTP 2FA + WebAuthn/Passkeys + recovery codes
   - `receptionist` and `provider` roles
   - Loyalty program & price promotions
   - Multi-warehouse / batch expiry / warehouse transfers
   - LAN Print Agent queue (`Q-10`)
   - Guest feedback & staff contracts/clock QR
4. **Update India-specific compliance requirements** (replace Spain VeriFactu / German TSE concepts with India GST/HSN/SAC decisions — `Q-01`).
5. **Confirm PostgreSQL version target** (16 vs 18) and **SQLAlchemy driver** (`asyncpg` Apache-2.0 vs `psycopg` LGPL-3.0).
6. **Confirm Redis license strategy** (pin Redis 7.2 BSD-3 vs Valkey BSD-3).

---

## 13. Unresolved Questions & Risks

- **Legal Risk (Critical):** Any developer working on ZAYQON POS who has read AGPL-3.0 Satisfecho source code increases clean-room contamination risk. Engage qualified IP/OSS counsel before implementation begins.
- **Scope Risk:** Satisfecho v2.3.172 has **92 ORM tables** and **49 Angular route directories** (plus marketing, careers, social posting, newsletter, MCP, LiveKit voice reservations). ZAYQON POS v1 must explicitly define MVP vs. deferred phases.
- **Naming Drift:** The 16 existing docs still say `CafeOS`; do not start coding until updated and approved as `ZAYQON POS`.
- **Unresolved Technical Questions:** All `Q-01`–`Q-13` from `MASTER_ARCHITECTURE.md` remain open, plus Satisfecho-parity decisions in §12 above.
