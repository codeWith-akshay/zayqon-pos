# CafeOS — Business Workflows

> **Version:** 1.0 | **Status:** Draft — Awaiting Human Approval

---

## 1. Order Lifecycle State Machine

```mermaid
stateDiagram-v2
    [*] --> draft: POS Hold / Cart Start
    [*] --> pending: QR / Online Submit
    draft --> confirmed: POS Confirm
    pending --> confirmed: Auto-Accept or Staff Accept
    pending --> cancelled: Reject / Timeout
    confirmed --> preparing: KDS/BDS Starts Ticket
    preparing --> ready: All Station Items Ready
    ready --> served: Waiter Marks Served (Dine-in)
    ready --> delivered: Courier Delivered (Delivery)
    served --> completed: Paid & Closed
    delivered --> completed: Paid & Closed
    confirmed --> cancelled: Void (Reason + Role)
    preparing --> cancelled: Manager Void (Audit + Stock Reversal Policy)
    completed --> [*]
    cancelled --> [*]
```

*Item-level statuses follow the same progression (`pending → confirmed → preparing → ready → served/delivered`, plus `cancelled`). Partial deliveries are supported natively.*

---

## 2. Customer QR Ordering & Tenant Razorpay Payment

```mermaid
sequenceDiagram
    actor Guest
    participant Web as Next.js (/menu/[token])
    participant API as FastAPI (/api/v1)
    participant DB as PostgreSQL (RLS)
    participant Rzp as Razorpay (Tenant Creds)
    participant Out as Worker / Outbox
    participant WS as Redis + WebSocket
    participant KDS as KDS / BDS / Waiter

    Guest->>Web: Scan Table QR
    Web->>API: POST /auth/guest/session {qr_token, pin?}
    API->>DB: Verify token_hash & table active
    API-->>Web: Guest session token (scoped to table_id)
    Web->>API: GET /qr/menu
    API-->>Web: Localized branch menu & tax info

    Guest->>Web: Place order (Idempotency-Key)
    Web->>API: POST /qr/orders
    API->>DB: Calculate prices/taxes, insert order + items + snapshots + outbox
    API-->>Web: 201 Created (order_id, total_paise)

    Guest->>Web: Click "Pay Now"
    Web->>API: POST /qr/payments/razorpay/order {order_id}
    API->>DB: Load encrypted tenant Razorpay keys & decrypt in memory
    API->>Rzp: Create Razorpay Order (amount = total_paise)
    Rzp-->>API: rzp_order_id
    API-->>Web: {rzp_order_id, public_key_id, amount_paise}

    Guest->>Rzp: Complete UPI / Card checkout
    Rzp-->>Web: {razorpay_payment_id, razorpay_signature}
    Web->>API: POST /payments/razorpay/verify
    API->>API: Verify HMAC-SHA256 signature + fetch capture status
    API->>DB: Update payment=captured, order.payment_status=paid, emit outbox
    Rzp-->>API: Webhook (raw body HMAC) -> idempotent webhook_events
    Out->>WS: Publish order.confirmed & payment.captured
    WS-->>KDS: Real-time ticket alert + audio chime
    WS-->>Guest: Live status tracker updated
```

---

## 3. POS Dine-In Order, KDS/BDS Routing & Stock Deduction

1. Cashier builds cart on `/pos` and previews totals via `POST /api/v1/pos/quote`.
2. Cashier submits `POST /api/v1/orders` with `Idempotency-Key`.
3. Backend opens ACID DB transaction:
   - Locks/increments `order_sequences` for `(branch_id, today)`.
   - Validates branch availability (86 list) and computes exact integer-paise subtotal, discount, service charge, tax components, and rounding.
   - Inserts `orders`, `order_items` (immutable snapshots), `order_item_modifiers`, `order_status_history`.
   - Routes items by `prep_station`: inserts `preparation_tickets` for `kitchen` and/or `bar`.
   - Posts `sale_deduction` rows to `stock_movements` (if configured stage = `confirmed`) using `SELECT ... FOR UPDATE` on `branch_inventory_balances`.
   - Writes `audit_logs` and `outbox_events` (`order.confirmed`, `kds.ticket_created`, `bds.ticket_created`).
4. Transaction commits. Outbox worker relays events to Redis Pub/Sub → WebSocket updates KDS, BDS, floor grid, and dashboard in real time.

---

## 4. Inventory Purchase Order → GRN Stock-In

```mermaid
flowchart LR
    A["Draft PO (Inventory Mgr)"] --> B["Send PO to Supplier"]
    B --> C["Deliveries Arrive"]
    C --> D["Record GRN (accepted & rejected qty)"]
    D --> E["Lock branch_inventory_balances"]
    E --> F["Insert stock_movements (purchase_receipt)"]
    F --> G["Update weighted avg_cost_paise"]
    G --> H{"All PO items received?"}
    H -->|No| I["PO Status: partially_received"]
    H -->|Yes| J["PO Status: received"]
```

---

## 5. Reservation & Walk-In Waitlist Flow

1. **Reservation:** Guest submits via `/reserve/[branchSlug]` (or staff creates in `/reservations`). Backend checks overlapping `reservations` + `branch_operating_hours` + table capacity. Confirmation triggers notification via outbox. On arrival, staff clicks **Seat** → marks table `occupied`, links optional order.
2. **Waitlist:** Host adds walk-in to `/reservations` waitlist tab. When a table frees (`cleaning` → `available`), host clicks **Notify** → sets `notified_at` + sends SMS/WhatsApp/Email alert. On arrival, host clicks **Seat**.

---

## 6. Tenant Onboarding & SaaS Subscription Upgrade

1. CafeOS provisions tenant (`status='trial'`) → seeds default roles, tax profile placeholder, tenant settings, and initial `tenant_owner` invite.
2. Owner logs in, adds branch, configures menu and **tenant's own Razorpay credentials** in `/settings`.
3. Owner visits `/subscription` → selects plan → `POST /api/v1/subscription/checkout` creates subscription/order using **CafeOS Platform Razorpay credentials** (never tenant credentials).
4. Payment webhook arrives at `/api/v1/webhooks/razorpay/platform` → raw body HMAC verified → stored in `webhook_events (source='razorpay_platform')` → updates `subscriptions.status='active'`, creates `subscription_invoices` and `subscription_payments`, unlocks plan limits (`max_branches`, `max_staff`).
