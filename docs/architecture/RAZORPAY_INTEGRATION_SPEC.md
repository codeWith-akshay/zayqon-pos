# CafeOS — Razorpay Integration Specification

> **Version:** 1.0 | **Status:** Draft — Awaiting Human Approval

---

## 1. Strict Dual-Account Isolation

CafeOS **completely separates** restaurant customer payments from CafeOS SaaS subscription billing:

| Dimension | Restaurant Customer Payments | CafeOS SaaS Subscriptions |
|---|---|---|
| **Beneficiary** | The Restaurant (`tenant`) | CafeOS Platform |
| **Credentials Source** | Tenant's own Razorpay account (`razorpay_tenant_configs`, AES-256-GCM encrypted in DB) | CafeOS environment secrets (`PLATFORM_RAZORPAY_KEY_ID`, `KEY_SECRET`, `WEBHOOK_SECRET`) |
| **Backend Module** | `payments` / `refunds` | `subscriptions` |
| **Database Tables** | `payments`, `payment_transactions`, `refunds` | `subscription_invoices`, `subscription_payments` |
| **Webhook Endpoint** | `POST /api/v1/webhooks/razorpay/tenant/{tenant_id}` | `POST /api/v1/webhooks/razorpay/platform` |
| **Webhook `source` tag** | `razorpay_tenant` | `razorpay_platform` |
| **Forbidden** | Never fall back to platform keys if a tenant has no keys configured. | Never read `razorpay_tenant_configs`. |

---

## 2. Tenant Credential Storage & Rotation

- Stored in `razorpay_tenant_configs` with `key_id_enc`, `key_secret_enc`, `webhook_secret_enc`, and `key_version`.
- Encrypted at rest using **AES-256-GCM** (master KEK loaded strictly from env/secret manager, never committed to git).
- API `GET /api/v1/settings/razorpay` returns only masked `key_id` (e.g., `rzp_live_****9a2f`), `mode`, `is_active`, and `verified_at`. `key_secret` and `webhook_secret` are **write-only**.
- Updating keys writes an `audit_logs` entry (`razorpay.config_updated`) with redacted snapshots.

---

## 3. Restaurant Checkout & Verification Flow

1. **Create Razorpay Order (Server-Side Only):**
   - Caller invokes `POST /api/v1/orders/{id}/payments/razorpay/order` (or `/qr/payments/razorpay/order`).
   - Backend loads order total (`total_paise - paid_paise`) from DB — **ignores any frontend-supplied amount**.
   - Decrypts tenant credentials in memory → calls Razorpay Orders API (`amount`, `currency='INR'`, `receipt=order_number`, `notes={tenant_id, order_id, payment_id}`).
   - Inserts `payments` row (`status='pending'`, `provider_order_id=rzp_order_id`).
   - Returns only `{payment_id, provider_order_id, key_id, amount_paise, currency}` to frontend.
2. **Verify Checkout Callback (Never Trust Frontend Alone):**
   - Frontend submits `{payment_id, razorpay_order_id, razorpay_payment_id, razorpay_signature}`.
   - Backend recomputes `HMAC-SHA256(key_secret, f"{razorpay_order_id}|{razorpay_payment_id}")` using constant-time comparison (`hmac.compare_digest`).
   - Backend calls Razorpay Fetch Payment API to confirm `status == 'captured'` (or `'authorized'` if auto-capture enabled) and `amount == payment.amount_paise`.
   - Inside an ACID transaction: marks `payments.status='captured'`, appends `payment_transactions`, updates `orders.paid_paise` and `orders.payment_status` (`partial` / `paid`), emits `outbox_events`.

---

## 4. Webhook Verification & Idempotency

Both webhook endpoints follow identical cryptographic rigor:

1. **Raw Body Preservation:** Read raw request bytes (`await request.body()`) BEFORE any JSON parsing. Nginx disables proxy buffering transformation.
2. **Signature Verification:**
   - Tenant webhook loads `webhook_secret` for `{tenant_id}` from `razorpay_tenant_configs`.
   - Platform webhook loads `PLATFORM_RAZORPAY_WEBHOOK_SECRET` from env.
   - Verify `X-Razorpay-Signature` via `hmac.compare_digest(computed_hex, header_sig)`.
   - Invalid signature → log security event + return `400 Bad Request` immediately (do not process).
3. **Deduplication:** Extract `x-razorpay-event-id` (or deterministic hash of event payload if absent). Insert into `webhook_events` with `UNIQUE (source, provider_event_id)`.
   - If duplicate (`UniqueViolation`), return `200 OK` immediately without double-processing.
4. **Fast Ack & Async Processing:** Return `200 OK` quickly after durable `webhook_events` insert; worker processes state transitions safely using row locks (`SELECT ... FOR UPDATE`).

Handled events:
- Tenant: `payment.authorized`, `payment.captured`, `payment.failed`, `refund.created`, `refund.processed`, `refund.failed`.
- Platform: `subscription.authenticated`, `subscription.activated`, `subscription.charged`, `subscription.pending`, `subscription.halted`, `subscription.cancelled`, `payment.captured`, `payment.failed`.

---

## 5. Refunds Flow

- Initiated via `POST /api/v1/payments/{payment_id}/refunds` with `Idempotency-Key`.
- Validated inside transaction holding row lock on `payments`: `refunded_paise + requested_amount <= amount_paise`.
- Manual payments (`cash`, etc.) mark refund immediately after approval.
- Razorpay payments call Razorpay Refund API using **tenant credentials**; `refunds.status` transitions `processing → succeeded/failed` via API response + webhook reconciliation.

---

## 6. Failure & Edge-Case Matrix

| Scenario | Handling |
|---|---|
| Frontend closes tab after paying | Webhook `payment.captured` reconciles the order reliably. |
| Duplicate checkout verify + webhook race | Row lock on `payments` ensures `paid_paise` increments exactly once. |
| Partial payment / split bill | Multiple `payments` rows link to one `orders.id`; `paid_paise` sums captured amounts. |
| Payment captured after order cancelled | Recorded as `captured`, flagged in `dashboard` / manager alerts for refund review. |
| Tenant credentials rotated mid-checkout | Keep `key_version` metadata; log clear error if verify fails and reconcile via support runbook. |
