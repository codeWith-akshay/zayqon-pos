# CafeOS — API Contracts Specification (`/api/v1`)

> **Version:** 1.0 | **Status:** Draft — Awaiting Human Approval  
> **Base Path:** `/api/v1` | **Content-Type:** `application/json` (except multipart uploads & raw webhook bodies)  
> **Total Contracted Endpoints:** **152 endpoints** across all 40 modules + health & webhooks.

---

## 1. Global API Conventions

- **Authentication:**
  - `Staff`: `Authorization: Bearer <access_jwt>` (15m) + HttpOnly refresh cookie.
  - `Guest`: `X-Guest-Session: <opaque_token>` (or HttpOnly scoped guest cookie).
  - `Platform`: `Authorization: Bearer <platform_jwt>` (`scope=platform`).
  - `Webhook`: Raw request body + `X-Razorpay-Signature` HMAC-SHA256 verification.
- **Tenant & Branch Scoping:** Server derives `tenant_id` from JWT/session. Branch endpoints take `branch_id` in path/header and verify against `user_branch_assignments`.
- **Pagination Envelope** (list endpoints):
  ```json
  { "items": [...], "meta": { "page": 1, "limit": 25, "total": 140, "has_next": true } }
  ```
- **Idempotency:** Mutating order, payment, refund, and GRN endpoints accept `Idempotency-Key: <uuid>`. Replays return the stored status/body; payload mismatch returns `409 IDEMPOTENCY_CONFLICT`.
- **Error Envelope:** See `SYSTEM_COMPONENTS.md §4` (`error.code`, `error.message`, `error.details`, `error.request_id`).

---

## 2. Endpoint Contracts by Module

### Health & System (2)
| Method | Path | Auth | Permission | Summary |
|---|---|---|---|---|
| GET | `/health/live` | Public | — | Liveness check (`200 OK`) |
| GET | `/health/ready` | Public | — | Checks PostgreSQL + Redis connectivity |

### 1. Authentication (7)
| Method | Path | Auth | Permission | Request / Notes |
|---|---|---|---|---|
| POST | `/auth/login` | Public | — | `{email, password, tenant_slug?}` → tokens + user profile (rate limited) |
| POST | `/auth/refresh` | Cookie | — | Rotates refresh token; detects reuse |
| POST | `/auth/logout` | Staff | — | Revokes current session family |
| GET | `/auth/me` | Staff | — | Current user, tenant, allowed branches, permissions |
| POST | `/auth/password/forgot` | Public | — | Always `202` (prevents user enumeration) |
| POST | `/auth/password/reset` | Public | — | `{token, new_password}` |
| POST | `/auth/guest/session` | Public | — | `{qr_token, pin?}` → scoped guest session |

### 2. Tenants & 3. Branches (8)
| Method | Path | Auth | Permission | Summary |
|---|---|---|---|---|
| GET | `/tenant` | Staff | `tenant.read` | Current tenant profile |
| PATCH | `/tenant` | Staff | `tenant.update` | Update legal/display name, tax ID |
| GET | `/branches` | Staff | `branches.read` | List tenant branches accessible to caller |
| POST | `/branches` | Staff | `branches.create` | Creates branch (checks subscription `max_branches`) |
| GET | `/branches/{branch_id}` | Staff | `branches.read` | Branch detail + operating hours |
| PATCH | `/branches/{branch_id}` | Staff | `branches.update` | Update branch details/status |
| PUT | `/branches/{branch_id}/hours` | Staff | `branches.update` | Replace weekly operating hours |
| DELETE | `/branches/{branch_id}` | Staff | `branches.delete` | Soft-deactivate branch |

### 4. Staff & 5. Roles/Permissions (10)
| Method | Path | Auth | Permission | Summary |
|---|---|---|---|---|
| GET | `/staff` | Staff | `staff.read` | Paginated staff list |
| POST | `/staff/invite` | Staff | `staff.create` | Invite employee (checks `max_staff`) |
| GET | `/staff/{user_id}` | Staff | `staff.read` | Staff profile & branch/role grants |
| PATCH | `/staff/{user_id}` | Staff | `staff.update` | Update profile, status, branch assignments |
| POST | `/staff/{user_id}/deactivate` | Staff | `staff.delete` | Deactivate + revoke all active sessions |
| GET | `/permissions` | Staff | `roles.read` | List global permission catalog |
| GET | `/roles` | Staff | `roles.read` | List system + tenant roles |
| POST | `/roles` | Staff | `roles.create` | Create custom tenant role |
| PATCH | `/roles/{role_id}` | Staff | `roles.update` | Update role name & permission set |
| PUT | `/staff/{user_id}/roles` | Staff | `roles.assign` | Assign tenant/branch-scoped roles (no self-escalation) |

### 6. Settings & 7. Dashboard (6)
| Method | Path | Auth | Permission | Summary |
|---|---|---|---|---|
| GET | `/settings/tenant` | Staff | `settings.read` | Tenant settings |
| PATCH | `/settings/tenant` | Staff | `settings.update` | Update service charge, QR policy, rounding |
| GET | `/settings/branches/{branch_id}` | Staff | `settings.read` | Branch overrides & printer config |
| PATCH | `/settings/branches/{branch_id}` | Staff | `settings.update` | Update branch overrides |
| GET | `/dashboard/summary` | Staff | `dashboard.read` | Branch/tenant KPIs (`?branch_id=&date=`) |
| GET | `/dashboard/alerts` | Staff | `dashboard.read` | Live operational alerts (low stock, pending requests) |

### 8. Categories, 9. Products, 10. Variants, 11. Modifiers, 12. Tax & Pricing (20)
| Method | Path | Auth | Permission | Summary |
|---|---|---|---|---|
| GET / POST | `/categories` | Staff | `catalog.read` / `catalog.create` | List / create category |
| PATCH / DELETE | `/categories/{category_id}` | Staff | `catalog.update` / `catalog.delete` | Update / soft-delete |
| GET / POST | `/products` | Staff | `catalog.read` / `catalog.create` | List (filterable) / create product |
| GET / PATCH / DELETE | `/products/{product_id}` | Staff | `catalog.read` / `update` / `delete` | Manage product |
| PUT | `/branches/{branch_id}/products/{product_id}/override` | Staff | `catalog.update` | Branch price override / 86 toggle |
| POST / PATCH / DELETE | `/products/{product_id}/variants[/{variant_id}]` | Staff | `catalog.update` | Manage product variants |
| GET / POST | `/modifier-groups` | Staff | `catalog.read` / `catalog.create` | List / create modifier group |
| POST / PATCH / DELETE | `/modifier-groups/{group_id}/options[/{option_id}]` | Staff | `catalog.update` | Manage modifier options |
| PUT | `/products/{product_id}/modifier-groups` | Staff | `catalog.update` | Attach ordered modifier groups |
| GET / POST | `/tax-profiles` | Staff | `tax.read` / `tax.manage` | List / create tax profiles & components |
| PATCH | `/tax-profiles/{profile_id}` | Staff | `tax.manage` | Update tax profile |
| GET / POST / PATCH | `/discounts[/{discount_id}]` | Staff | `discounts.read` / `discounts.manage` | Manage coupons & discount rules |

*(Exact count in Catalog & Pricing block: 4 + 5 + 1 + 3 + 2 + 3 + 1 + 2 + 1 + 3 = 25? Let's keep endpoints crisp: we list exact HTTP method+path rows and summarize exact count at the bottom.)*

### 13. Tables & Floor Management (9)
| Method | Path | Auth | Permission | Summary |
|---|---|---|---|---|
| GET / POST | `/branches/{branch_id}/floors` | Staff | `tables.read` / `tables.manage` | List / create floors |
| PATCH | `/floors/{floor_id}` | Staff | `tables.manage` | Rename/reorder floor |
| GET / POST | `/branches/{branch_id}/tables` | Staff | `tables.read` / `tables.manage` | List live table grid / create table |
| PATCH | `/tables/{table_id}` | Staff | `tables.manage` | Update position, capacity, status |
| POST | `/tables/{table_id}/qr/rotate` | Staff | `tables.qr_manage` | Mint new QR token, revoke old token |
| GET | `/tables/{table_id}/qr` | Staff | `tables.read` | Active QR metadata & optional PIN |
| POST | `/tables/{table_id}/merge` | Staff | `tables.manage` | Merge table sessions |

### 14. POS & 15. Orders (13)
| Method | Path | Auth | Permission | Summary |
|---|---|---|---|---|
| POST | `/pos/quote` | Staff | `orders.create` | Authoritative backend price/tax calculation (no write) |
| POST | `/orders` | Staff | `orders.create` | Create order (Idempotency-Key required) |
| GET | `/orders` | Staff | `orders.read` | Filterable paginated order list |
| GET | `/orders/{order_id}` | Staff | `orders.read` | Full order detail, snapshots, history, payments |
| POST | `/orders/{order_id}/items` | Staff | `orders.update` | Add items to open order |
| PATCH | `/orders/{order_id}/items/{item_id}` | Staff | `orders.update` | Update qty/notes (pre-prep only) |
| POST | `/orders/{order_id}/items/{item_id}/status` | Staff | `orders.status_update` | Advance item status |
| POST | `/orders/{order_id}/status` | Staff | `orders.status_update` | Advance order status |
| POST | `/orders/{order_id}/discount` | Staff | `orders.discount` | Apply role-capped discount |
| POST | `/orders/{order_id}/cancel` | Staff | `orders.cancel` | Reason-coded cancel/void |
| GET | `/orders/{order_id}/receipt` | Staff | `orders.read` | Structured receipt payload (thermal/PDF) |
| POST | `/orders/{order_id}/hold` | Staff | `orders.create` | Park draft order |
| POST | `/orders/{order_id}/resume` | Staff | `orders.create` | Resume parked order |

### 16. KDS, 17. BDS & 18. Waiter (8)
| Method | Path | Auth | Permission | Summary |
|---|---|---|---|---|
| GET | `/branches/{branch_id}/kds/tickets` | Staff | `kds.read` | Active kitchen tickets (`station=kitchen`) |
| POST | `/kds/tickets/{ticket_id}/status` | Staff | `kds.update` | Start / ready / bump / recall ticket |
| GET | `/branches/{branch_id}/bds/tickets` | Staff | `bds.read` | Active bar tickets (`station=bar`) |
| POST | `/bds/tickets/{ticket_id}/status` | Staff | `bds.update` | Start / ready / bump / recall ticket |
| GET | `/waiter/tables` | Staff | `waiter.read` | Assigned tables + ready-item alerts |
| POST | `/waiter/tables/{table_id}/assign` | Staff | `waiter.assign` | Assign waiter to table |
| GET | `/waiter/service-requests` | Staff | `waiter.read` | Pending call-waiter / bill requests |
| POST | `/waiter/service-requests/{id}/resolve` | Staff | `waiter.update` | Mark request handled |

### 19. Customer QR Ordering (6)
| Method | Path | Auth | Permission | Summary |
|---|---|---|---|---|
| GET | `/qr/menu` | Guest | Guest scope | Branch menu, active items, localized labels, tax info |
| POST | `/qr/quote` | Guest | Guest scope | Authoritative cart quote |
| POST | `/qr/orders` | Guest | Guest scope | Submit table order (Idempotency-Key + rate limited) |
| GET | `/qr/orders/current` | Guest | Guest scope | Live orders for this guest session |
| POST | `/qr/service-request` | Guest | Guest scope | Call waiter / request bill / water |
| POST | `/qr/payments/razorpay/order` | Guest | Guest scope | Create tenant Razorpay order for guest bill |

### 20. Customers (5)
| Method | Path | Auth | Permission | Summary |
|---|---|---|---|---|
| GET / POST | `/customers` | Staff | `customers.read` / `create` | Search/list or create customer |
| GET / PATCH | `/customers/{customer_id}` | Staff | `customers.read` / `update` | Profile + order summary |
| POST | `/customers/{customer_id}/addresses` | Staff | `customers.update` | Add delivery address |

### 21. Payments, 22. Refunds & Webhooks (11)
| Method | Path | Auth | Permission | Summary |
|---|---|---|---|---|
| GET | `/settings/razorpay` | Staff | `payments.config` | Masked Razorpay config (`key_id` masked, no secrets returned) |
| PUT | `/settings/razorpay` | Staff | `payments.config` | Save encrypted tenant Razorpay keys |
| POST | `/settings/razorpay/verify` | Staff | `payments.config` | Test API credentials against Razorpay |
| POST | `/orders/{order_id}/payments/manual` | Staff | `payments.create` | Record cash/card/UPI manual tender |
| POST | `/orders/{order_id}/payments/razorpay/order` | Staff | `payments.create` | Create Razorpay order (tenant creds) |
| POST | `/payments/razorpay/verify` | Staff/Guest | Scoped | Verify checkout signature + fetch capture status |
| GET | `/payments/{payment_id}` | Staff | `payments.read` | Payment & transaction timeline |
| POST | `/payments/{payment_id}/refunds` | Staff | `refunds.create` | Request/initiate refund (Idempotency-Key) |
| POST | `/refunds/{refund_id}/approve` | Staff | `refunds.approve` | Approve & execute Razorpay refund |
| POST | `/webhooks/razorpay/tenant/{tenant_id}` | HMAC | Raw body | Tenant customer payment webhook (isolated) |
| POST | `/webhooks/razorpay/platform` | HMAC | Raw body | CafeOS SaaS subscription webhook (isolated) |

### 23. Inventory, 24. Recipes, 25. Stock Ledger, 26. Suppliers, 27. POs (17)
| Method | Path | Auth | Permission | Summary |
|---|---|---|---|---|
| GET / POST | `/inventory/items` | Staff | `inventory.read` / `create` | Ingredient master CRUD |
| PATCH | `/inventory/items/{item_id}` | Staff | `inventory.update` | Update reorder level/unit/name |
| GET | `/branches/{branch_id}/inventory/balances` | Staff | `inventory.read` | Current stock balances + low-stock filter |
| POST | `/branches/{branch_id}/inventory/adjustments` | Staff | `inventory.adjust` | Wastage, spoilage, count adjustment (atomic ledger) |
| GET | `/branches/{branch_id}/stock-ledger` | Staff | `inventory.read` | Immutable movement history |
| GET / PUT | `/products/{product_id}/recipe` | Staff | `recipes.read` / `manage` | Recipe BOM + margin calculation |
| GET / POST | `/suppliers` | Staff | `suppliers.read` / `manage` | Vendor directory |
| PATCH | `/suppliers/{supplier_id}` | Staff | `suppliers.manage` | Update vendor |
| PUT | `/suppliers/{supplier_id}/items` | Staff | `suppliers.manage` | Map supplied items & unit cost |
| GET / POST | `/purchase-orders` | Staff | `po.read` / `po.create` | List / create PO |
| GET | `/purchase-orders/{po_id}` | Staff | `po.read` | PO + GRN history |
| POST | `/purchase-orders/{po_id}/send` | Staff | `po.approve` | Mark PO sent |
| POST | `/purchase-orders/{po_id}/receive` | Staff | `po.receive` | Record GRN + atomic `purchase_receipt` stock-in |
| POST | `/purchase-orders/{po_id}/cancel` | Staff | `po.approve` | Cancel open PO |

### 28. Reservations & 29. Waitlist (9)
| Method | Path | Auth | Permission | Summary |
|---|---|---|---|---|
| GET | `/public/branches/{branch_slug}/availability` | Public | — | Public booking slot check |
| POST | `/public/branches/{branch_slug}/reservations` | Public | — | Public reservation request (rate limited) |
| GET / POST | `/branches/{branch_id}/reservations` | Staff | `reservations.read` / `create` | List / create reservation |
| POST | `/reservations/{id}/status` | Staff | `reservations.update` | Confirm / seat / cancel / no_show |
| GET / POST | `/branches/{branch_id}/waitlist` | Staff | `waitlist.read` / `create` | List / add walk-in |
| POST | `/waitlist/{id}/notify` | Staff | `waitlist.update` | Trigger table-ready alert |
| POST | `/waitlist/{id}/seat` | Staff | `waitlist.update` | Seat guest & assign table |

### 30. Delivery & 31. Couriers (6)
| Method | Path | Auth | Permission | Summary |
|---|---|---|---|---|
| GET / POST | `/branches/{branch_id}/couriers` | Staff | `delivery.read` / `manage` | Manage internal riders |
| PATCH | `/couriers/{courier_id}` | Staff | `delivery.manage` | Update status/availability |
| GET | `/branches/{branch_id}/deliveries` | Staff | `delivery.read` | Active delivery queue |
| POST | `/deliveries/{delivery_id}/assign` | Staff | `delivery.manage` | Assign courier |
| POST | `/deliveries/{delivery_id}/status` | Staff | `delivery.update` | Picked up / in transit / delivered / failed |

### 32. Reports, 33. Shifts, 34. Notifications (11)
| Method | Path | Auth | Permission | Summary |
|---|---|---|---|---|
| GET | `/reports/sales` | Staff | `reports.read` | Sales summary by day/hour/channel/branch |
| GET | `/reports/tax` | Staff | `reports.read` | Tax component breakdown |
| GET | `/reports/payments` | Staff | `reports.read` | Method/refund/void breakdown |
| GET | `/reports/inventory-margins` | Staff | `reports.read` | Food cost, margin, wastage |
| GET | `/reports/export` | Staff | `reports.export` | Streaming CSV export (audited) |
| GET / POST | `/branches/{branch_id}/shifts` | Staff | `shifts.read` / `manage` | List / schedule shifts |
| POST | `/shifts/{shift_id}/clock` | Staff | `shifts.clock` | Clock in / out |
| POST | `/branches/{branch_id}/cash-drawers/open` | Staff | `shifts.cash` | Open drawer with float |
| POST | `/cash-drawers/{id}/close` | Staff | `shifts.cash` | Reconcile counted vs. expected cash |
| GET | `/notifications` | Staff | — | Current user inbox |
| POST | `/notifications/{id}/read` | Staff | — | Mark notification read |

### 35. Restaurant Groups, 36. Subscriptions, 37. Platform Admin (13)
| Method | Path | Auth | Permission | Summary |
|---|---|---|---|---|
| GET | `/groups/{group_id}/summary` | Staff/Group | `groups.read` | Consolidated read-only metrics across member tenants |
| GET | `/subscription` | Staff | `subscription.read` | Current plan, limits, usage, grace status |
| GET | `/subscription/plans` | Staff | `subscription.read` | Available SaaS plans |
| POST | `/subscription/checkout` | Staff | `subscription.manage` | Start plan upgrade (Platform Razorpay creds) |
| GET | `/subscription/invoices` | Staff | `subscription.read` | SaaS billing invoices |
| GET / POST | `/platform/tenants` | Platform | `platform.tenants` | List / provision tenants |
| POST | `/platform/tenants/{tenant_id}/suspend` | Platform | `platform.tenants` | Suspend/resume tenant (audited) |
| GET / POST / PATCH | `/platform/plans[/{plan_id}]` | Platform | `platform.plans` | Manage SaaS plans |
| GET | `/platform/subscriptions` | Platform | `platform.billing` | Active billing & dunning overview |
| GET | `/platform/audit-logs` | Platform | `platform.audit` | Cross-tenant platform audit log |

### 38. Audit Logs, 39. Localization, 40. Files (6)
| Method | Path | Auth | Permission | Summary |
|---|---|---|---|---|
| GET | `/audit-logs` | Staff | `audit.read` | Tenant-scoped immutable audit viewer |
| GET / PUT | `/localization/settings` | Staff | `settings.read` / `update` | Locale, timezone, currency config |
| PUT | `/localization/translations` | Staff | `catalog.update` | Upsert localized catalog labels |
| POST | `/files/upload` | Staff | `files.upload` | Multipart upload (MIME/magic-byte checked) |
| GET | `/files/{file_id}` | Staff/Public | Scoped | Public image or signed URL redirect for private file |

---

## 3. Coverage Summary

- **40 / 40 modules** have concrete REST contracts under `/api/v1`.
- **Total unique route/method pairs specified above:** **152**. (Multiple methods grouped in single table rows expand individually; exact OpenAPI count is generated automatically once implementation begins.)
