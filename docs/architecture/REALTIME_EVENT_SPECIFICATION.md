# CafeOS — Real-Time Event Specification

> **Version:** 1.0 | **Status:** Draft — Awaiting Human Approval

---

## 1. Architecture Overview

CafeOS uses a **dedicated WebSocket service (`ws`)** backed by **Redis Pub/Sub** and fed reliably by a PostgreSQL **transactional outbox**.

```
Domain DB Transaction (orders / payments / tables / kds / waiter)
  └── Inserts row into outbox_events (status='pending')
        └── COMMIT
              └── Worker polls outbox (FOR UPDATE SKIP LOCKED)
                    └── PUBLISH to Redis channel
                          └── ws service subscribes & fan-outs to authorized sockets
                                └── Client receives event (or refreshes REST on reconnect)
```

---

## 2. WebSocket Connection & Authentication

- **Endpoints:**
  - Staff: `wss://<domain>/ws/staff?branch_id=<uuid>` (auth via short-lived ticket obtained from `Authorization` / HttpOnly cookie — never put long-lived JWTs in URL query strings).
  - Guest QR: `wss://<domain>/ws/guest` (auth via guest session cookie / one-time WS handshake auth frame).
- **Authorization on Connect:**
  1. Verify user/guest token signature and expiry.
  2. Verify tenant is active and user has access to `branch_id`.
  3. Bind connection strictly to its allowed channel subscriptions (client cannot send arbitrary `SUBSCRIBE tenant:other_uuid` commands).
- **Heartbeat:** Server sends `ping` every 25s; client responds `pong` within 10s. Dead sockets are cleaned up automatically.

---

## 3. Redis Pub/Sub Channel Naming

| Channel Pattern | Audience | Purpose |
|---|---|---|
| `t:{tenant_id}:b:{branch_id}:orders` | Cashier, Manager, Waiter | Order lifecycle updates |
| `t:{tenant_id}:b:{branch_id}:kds` | Kitchen Display (`kds.read`) | Kitchen station tickets & alerts |
| `t:{tenant_id}:b:{branch_id}:bds` | Bar Display (`bds.read`) | Bar station tickets & alerts |
| `t:{tenant_id}:b:{branch_id}:tables` | Floor/POS/Waiter | Table status & QR session updates |
| `t:{tenant_id}:b:{branch_id}:waiter` | Waiter (`waiter.read`) | Call-waiter & ready-item alerts |
| `t:{tenant_id}:b:{branch_id}:inventory` | Manager, Inventory Mgr | Low-stock alerts |
| `t:{tenant_id}:u:{user_id}:notifications` | Specific user | Personal in-app notifications |
| `t:{tenant_id}:g:{guest_session_id}` | Single QR guest session | Live order & payment status for that guest only |

---

## 4. Canonical Event Envelope

```json
{
  "event_id": "0194b8c1-7d2a-7c90-a1b2-3c4d5e6f7890",
  "event_type": "order.status_changed",
  "schema_version": 1,
  "occurred_at": "2026-12-31T10:30:45.123Z",
  "tenant_id": "0194...",
  "branch_id": "0194...",
  "aggregate_type": "order",
  "aggregate_id": "0194...",
  "payload": {
    "order_number": "ORD-0042",
    "from_status": "preparing",
    "to_status": "ready",
    "table_code": "T-04"
  }
}
```

---

## 5. Event Catalog

| `event_type` | Channel(s) | Trigger |
|---|---|---|
| `order.created` | `orders`, `tables` | New POS/Waiter/QR order committed |
| `order.confirmed` | `orders`, `kds`/`bds`, `guest` | Order accepted & routed |
| `order.status_changed` | `orders`, `waiter`, `guest` | Order status transition |
| `order.item_status_changed` | `orders`, `kds`/`bds`, `waiter`, `guest` | Single item bumped/ready/served |
| `order.cancelled` | `orders`, `kds`/`bds`, `tables`, `guest` | Order voided/cancelled |
| `kds.ticket_created` / `updated` | `kds` | Kitchen ticket lifecycle |
| `bds.ticket_created` / `updated` | `bds` | Bar ticket lifecycle |
| `table.status_changed` | `tables` | Available/occupied/billing/cleaning |
| `waiter.service_requested` | `waiter` | Guest pressed Call Waiter / Request Bill |
| `waiter.service_resolved` | `waiter`, `guest` | Staff acknowledged request |
| `payment.captured` | `orders`, `guest` | Verified Razorpay or manual capture |
| `refund.updated` | `orders` | Refund approved/succeeded/failed |
| `inventory.low_stock` | `inventory`, `notifications` | Balance crossed below `reorder_level` |
| `reservation.created` / `updated` | `tables`, `notifications` | New booking or status change |
| `waitlist.updated` | `tables` | Queue entry added/notified/seated |
| `delivery.status_changed` | `orders` | Courier assignment / delivery milestone |

---

## 6. Reliability, Reconnection & Ordering

1. **At-Least-Once Delivery:** Clients deduplicate by `event_id` (keep recent ring buffer of 500 IDs).
2. **Exponential Backoff Reconnect:** `1s → 2s → 4s → 8s → max 30s` with random jitter.
3. **Mandatory REST Refresh After Reconnect:** Because Redis Pub/Sub is ephemeral (no history replay), every client **must** invalidate and re-fetch its active REST state (`GET /orders`, `/kds/tickets`, `/tables`) immediately upon reconnecting.
4. **Dead-Letter Outbox Handling:** Events failing Redis publish after 10 attempts move to `status='dead_letter'` with structured error alert for ops triage.
5. **No Sensitive Data in Events:** Never emit secrets, tokens, full card/bank details, or unnecessary customer PII over WebSockets.
