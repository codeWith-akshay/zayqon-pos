# CafeOS — Module Specifications (All 40 Required Modules)

> **Version:** 1.0 | **Status:** Draft — Awaiting Human Approval  
> **Coverage:** 40 / 40 required modules explicitly specified. None omitted.

Every backend module under `backend/app/modules/<slug>/` adheres to the standard structure: `models.py`, `schemas.py`, `router.py`, `service.py`, `repository.py`, `permissions.py`, `tests/`.

---

## Tier 0: Identity, Tenancy & Configuration

### 1. Authentication (`auth`)
- **Purpose:** Staff, owner, and platform-admin login, token issuance/rotation, logout, password reset, MFA readiness, and guest QR session minting.
- **Key Entities:** `users`, `user_sessions`, `password_reset_tokens`, `guest_sessions`.
- **Core Capabilities:** Argon2id password hashing; short-lived JWT access token (15 min) + rotating refresh token stored as SHA-256 hash in `user_sessions` (HttpOnly, Secure, SameSite=Lax cookie); token reuse detection revoking session family; login rate limiting & lockout; explicit `/api/v1/auth/guest/session` for QR tokens.
- **Dependencies:** `tenants`, `branches`, `roles_permissions`, `audit_logs`.
- **Edge Cases:** Suspended tenant/user immediately invalidated via Redis revocation check; clock-skew tolerance (30s).

### 2. Tenant Management (`tenants`)
- **Purpose:** Lifecycle management of restaurant businesses (`tenants`) on CafeOS.
- **Key Entities:** `tenants`, `tenant_domains` (optional custom domain readiness).
- **Core Capabilities:** Tenant creation/onboarding (platform-triggered or self-signup), unique slug, legal name, GSTIN/tax ID, status (`trial`, `active`, `past_due`, `suspended`, `archived`), default currency & timezone.
- **Dependencies:** `audit_logs`, `subscriptions` (via outbox/service), `roles_permissions` (seeds default tenant roles on creation).

### 3. Branch Management (`branches`)
- **Purpose:** Physical or virtual restaurant outlets (dine-in locations, cloud kitchens, kiosks) under a tenant.
- **Key Entities:** `branches`, `branch_operating_hours`, `user_branch_assignments`.
- **Core Capabilities:** CRUD for branches, operating hours per weekday, address/geo metadata, active/inactive toggle, branch-level receipt prefix, capacity limits enforced against active `subscriptions`.
- **Dependencies:** `tenants`, `subscriptions`, `audit_logs`.

### 4. Staff Management (`staff`)
- **Purpose:** Onboarding, profile, branch assignments, status, and PIN login (fast POS terminal switching — optional) for restaurant employees.
- **Key Entities:** `users` (tenant-scoped), `staff_profiles`, `user_branch_assignments`.
- **Core Capabilities:** Invite staff via email token, assign roles per tenant or specific branches, deactivate/offboard staff (revokes active sessions immediately), optional hashed 4–6 digit POS quick-switch PIN.
- **Dependencies:** `auth`, `branches`, `roles_permissions`, `audit_logs`.

### 5. Roles and Permissions (`roles_permissions`)
- **Purpose:** Dynamic RBAC system with system-seeded templates and tenant-customizable roles.
- **Key Entities:** `permissions` (global catalog), `roles` (system template or tenant-scoped), `role_permissions`, `user_roles`.
- **Core Capabilities:** Granular `<module>.<action>` permissions (e.g., `orders.cancel`, `refunds.approve`, `inventory.adjust`). Supports tenant-wide or branch-scoped role grants. Prevents privilege escalation (a user cannot grant permissions they do not hold).
- **Dependencies:** `tenants`, `branches`, `audit_logs`.

### 6. Restaurant Settings (`settings`)
- **Purpose:** Tenant-wide and branch-overridable operational configuration.
- **Key Entities:** `tenant_settings`, `branch_settings`, `razorpay_tenant_configs` (encrypted credentials — referenced by `payments`).
- **Core Capabilities:** Service charge %, default order types enabled (dine-in, takeaway, delivery, QR), auto-accept QR orders toggle, optional QR table PIN toggle, kitchen/bar routing rules, invoice footer/legal header, rounding mode.
- **Dependencies:** `tenants`, `branches`, `files`, `tax_pricing`, `audit_logs`.

### 7. Dashboard (`dashboard`)
- **Purpose:** Operational command center summarizing live branch/tenant performance.
- **Key Entities:** Read-only aggregated queries over `orders`, `payments`, `tables`, `inventory_balances`, `reservations`, `waitlist_entries` (optional materialized/cached snapshots in Redis for 15–30s).
- **Core Capabilities:** Today's net sales, order count by channel, average order value, open tables vs. occupied, pending KDS/BDS tickets, low-stock alerts, upcoming reservations.
- **Dependencies:** `orders`, `payments`, `tables`, `inventory`, `reservations`, `waitlist`.

---

## Tier 1: Catalog & Pricing

### 8. Categories (`categories`)
- **Purpose:** Hierarchical or flat menu grouping with display ordering and station routing defaults.
- **Key Entities:** `categories`.
- **Core Capabilities:** Create/reorder/toggle visibility, parent category support (1 level), time-based availability (e.g., Breakfast 07:00–11:00), default preparation station (`kitchen`, `bar`, `none`).
- **Dependencies:** `tenants`, `branches`, `files`.

### 9. Products (`products`)
- **Purpose:** Sellable menu items (food, beverages, combos).
- **Key Entities:** `products`, `branch_product_overrides`.
- **Core Capabilities:** SKU, name, description, dietary tags (`veg`, `non_veg`, `vegan`, `egg`, allergen flags), base price in paise, tax profile link, prep station (`kitchen` / `bar` / `direct`), branch-level price override & 86/out-of-stock toggle, preparation time estimate (minutes).
- **Dependencies:** `categories`, `tax_pricing`, `files`, `branches`.

### 10. Product Variants (`product_variants`)
- **Purpose:** Size/portion options of a product (e.g., Regular / Large, Half / Full, 250ml / 500ml).
- **Key Entities:** `product_variants`.
- **Core Capabilities:** Absolute price or price delta (in paise), SKU, default flag, sort order, independent active toggle, optional recipe linkage per variant.
- **Dependencies:** `products`.

### 11. Modifiers and Add-ons (`modifiers`)
- **Purpose:** Customizable option groups attached to products (e.g., Extra Cheese, Spice Level, Milk Type, No Onion).
- **Key Entities:** `modifier_groups`, `modifier_options`, `product_modifier_groups`.
- **Core Capabilities:** Min/max selection rules (single-select required vs. multi-select optional), price delta per option in paise, default selections, sort order, free-text kitchen note toggle.
- **Dependencies:** `products`.

### 12. Tax and Pricing (`tax_pricing`)
- **Purpose:** Authoritative backend tax calculation, service charge, discounts, and rounding engine.
- **Key Entities:** `tax_profiles`, `tax_components`, `discounts`.
- **Core Capabilities:** Tax-inclusive and tax-exclusive calculation; multi-component taxes (e.g., CGST 2.5% + SGST 2.5%); rounding to nearest rupee or exact paise (configured per tenant); coupon/manual discount rules with role-gated max discount %; deterministic integer-paise arithmetic with explicit remainder distribution. *GST/HSN/SAC compliance nuances: Needs Human Confirmation (Q-01).*
- **Dependencies:** `tenants`, `settings`.

---

## Tier 2: Floor, Ordering & Fulfillment

### 13. Tables and Floor Management (`tables`)
- **Purpose:** Physical layout of dining areas, table groups, statuses, and QR token lifecycle.
- **Key Entities:** `floors`, `dining_tables`, `table_groups`, `table_qr_tokens`.
- **Core Capabilities:** Floor/zone CRUD, drag-and-drop canvas coordinates (`pos_x`, `pos_y`, `width`, `height`, `shape`), capacity, live status (`available`, `occupied`, `reserved`, `billing`, `cleaning`), merge/split table sessions, cryptographically random QR tokens (SHA-256 hashed in DB) with instant rotation/revocation, optional rotating table PIN (Q-03).
- **Dependencies:** `branches`, `audit_logs`, `outbox`.

### 14. POS (`pos`)
- **Purpose:** Fast cashier/counter terminal orchestration over orders, payments, and receipts.
- **Key Entities:** `pos_registers` (optional till/shift binding); orchestrates `orders`, `payments`, `tables`.
- **Core Capabilities:** Order quote preview (authoritative backend math), hold/park order, resume parked order, quick dine-in/takeaway/delivery checkout, split bill initiation, cash tender & change calculation, receipt payload generation (thermal/PDF/print view).
- **Dependencies:** `products`, `tax_pricing`, `tables`, `orders`, `payments`, `staff_shifts`.

### 15. Order Management (`orders`)
- **Purpose:** Single source of truth for all order lifecycles across POS, Waiter, QR, and Delivery channels.
- **Key Entities:** `orders`, `order_items`, `order_item_modifiers`, `order_status_history`, `order_item_status_history`, `order_sequences`.
- **Core Capabilities:** Sequential human-readable order numbers per branch/day (`#ORD-0042`); immutable snapshots of product name, variant, modifier names, unit prices, and tax breakdown; item-level and order-level status machines (`draft` → `pending` → `confirmed` → `preparing` → `ready` → `served`/`delivered` → `completed`, plus `cancelled`/`voided`); partial deliveries; idempotent order creation; reason-coded cancellation/void; transactional outbox emission.
- **Dependencies:** `branches`, `products`, `product_variants`, `modifiers`, `tax_pricing`, `tables`, `customers`, `inventory` (via outbox/service), `outbox`.

### 16. Kitchen Display System (`kds`)
- **Purpose:** Real-time ticket screen for kitchen line cooks.
- **Key Entities:** `preparation_tickets`, `preparation_ticket_items` (shared table with BDS, filtered by `station='kitchen'`).
- **Core Capabilities:** Color-coded ticket aging timers (green/amber/red thresholds), bump/start/ready per item or whole ticket, recall recently bumped ticket, audio alert triggers on new ticket/modification/cancel, filter by kitchen sub-station (e.g., Hot, Cold, Grill).
- **Dependencies:** `orders`, `outbox`, `settings`.

### 17. Bar Display System (`bds`)
- **Purpose:** Real-time ticket screen for bartenders/baristas.
- **Key Entities:** `preparation_tickets`, `preparation_ticket_items` (filtered by `station='bar'`).
- **Core Capabilities:** Independent queue and SLA timers for beverages, instant status updates back to `orders` and `waiter`, audio alerts, station filtering (Coffee, Mocktails, Alcohol).
- **Dependencies:** `orders`, `outbox`, `settings`.

### 18. Waiter Management (`waiter`)
- **Purpose:** Mobile-friendly workflow for floor staff serving assigned tables.
- **Key Entities:** `table_assignments`, `service_requests` (e.g., "Call Waiter", "Request Bill", "Water").
- **Core Capabilities:** Assigned table overview, live order item readiness alerts, one-tap "Mark Served", accept/resolve guest service requests from QR menu, quick add-item to active table order.
- **Dependencies:** `tables`, `orders`, `staff`, `outbox`.

### 19. Customer QR Ordering (`qr_ordering`)
- **Purpose:** App-free mobile ordering experience triggered by scanning a table's QR code.
- **Key Entities:** Uses `table_qr_tokens` (via `tables`), `guest_sessions` (via `auth`), creates orders via `orders`.
- **Core Capabilities:** Validate QR token → optional table PIN → issue restricted guest session cookie/token; browse branch-active menu with images/allergens/dietary filters; submit orders (idempotent); live order status tracker; "Call Waiter" / "Request Bill"; pay online via tenant Razorpay checkout. Strict rate limiting and anti-abuse controls.
- **Dependencies:** `auth`, `tables`, `categories`, `products`, `product_variants`, `modifiers`, `orders`, `payments`, `waiter`.

### 20. Customer Management (`customers`)
- **Purpose:** Tenant-scoped guest directory and CRM.
- **Key Entities:** `customers`, `customer_addresses`, `customer_notes`.
- **Core Capabilities:** Deduplicate by `(tenant_id, phone)` or `(tenant_id, email)`, order history summary, lifetime spend (paise), visit count, dietary/allergy notes, consent flags for marketing/WhatsApp notifications (DPDP compliance readiness).
- **Dependencies:** `tenants`, `orders`.

---

## Tier 3: Payments & Refunds

### 21. Payments (`payments`)
- **Purpose:** All restaurant customer payment flows (online Razorpay + manual cash/card/UPI/wallet).
- **Key Entities:** `razorpay_tenant_configs`, `payments`, `payment_transactions`, `webhook_events`.
- **Core Capabilities:** Encrypted storage of each tenant's Razorpay `key_id`, `key_secret`, `webhook_secret`; server-side Razorpay order creation using **tenant credentials only**; checkout signature verification (HMAC-SHA256); payment capture confirmation; raw-body webhook ingestion with idempotency; split/partial payments across methods; manual tender recording. **Completely isolated from SaaS subscription payments.**
- **Dependencies:** `orders`, `tenants`, `branches`, `encryption`, `outbox`, `audit_logs`.

### 22. Refunds (`refunds`)
- **Purpose:** Full and partial refunds for online (Razorpay) and manual payments.
- **Key Entities:** `refunds`.
- **Core Capabilities:** Permission-gated refund initiation and optional manager approval; server-side Razorpay Refund API call using tenant credentials; tracks `requested` → `approved` → `processing` → `succeeded` / `failed` / `rejected`; validates cumulative refund ≤ captured payment amount; updates order payment status; records audit log.
- **Dependencies:** `payments`, `orders`, `audit_logs`, `outbox`.

---

## Tier 4: Inventory & Supply Chain

### 23. Inventory (`inventory`)
- **Purpose:** Ingredient/raw-material master catalog and current stock balances per branch.
- **Key Entities:** `inventory_items`, `inventory_units`, `branch_inventory_balances`.
- **Core Capabilities:** SKU, base unit (`g`, `ml`, `pcs`, etc.), reorder threshold, par level, weighted average cost (paise per unit), active/inactive status, low-stock alert flag, branch-level balance maintained exclusively via `stock_ledger` atomic transactions.
- **Dependencies:** `tenants`, `branches`, `stock_ledger`.

### 24. Recipes (`recipes`)
- **Purpose:** Bill of Materials (BOM) mapping products/variants/modifiers to ingredient consumption.
- **Key Entities:** `recipes`, `recipe_items`.
- **Core Capabilities:** Ingredient quantity + waste factor % per serving, food cost & gross margin calculation (in paise/basis points), versioned recipe updates, automatic stock deduction trigger when an order reaches the configured deduction stage (`confirmed` vs. `preparing` vs. `completed` — configurable per tenant).
- **Dependencies:** `products`, `product_variants`, `modifiers`, `inventory`.

### 25. Stock Ledger (`stock_ledger`)
- **Purpose:** Immutable, append-only ledger of every inventory quantity change.
- **Key Entities:** `stock_movements`.
- **Core Capabilities:** Row-level locking (`SELECT ... FOR UPDATE`) on `branch_inventory_balances` to prevent race conditions; rejects negative stock unless explicitly allowed by tenant setting; movement types (`purchase_receipt`, `sale_deduction`, `sale_reversal`, `wastage`, `spoilage`, `adjustment_in`, `adjustment_out`, `transfer_in`, `transfer_out`, `opening_balance`); mandatory source reference (`reference_type`, `reference_id`).
- **Dependencies:** `inventory`, `audit_logs`.

### 26. Suppliers (`suppliers`)
- **Purpose:** Vendor directory and supplier-item catalog mapping.
- **Key Entities:** `suppliers`, `supplier_items`.
- **Core Capabilities:** Contact details, GSTIN/tax ID, payment terms, lead time days, default unit cost per ingredient (paise), active/inactive status. *External supplier self-service portal: Needs Human Confirmation (Q-06).*
- **Dependencies:** `tenants`, `inventory`.

### 27. Purchase Orders (`purchase_orders`)
- **Purpose:** Procurement lifecycle from draft PO to Goods Received Note (GRN) stock-in.
- **Key Entities:** `purchase_orders`, `purchase_order_items`, `goods_receipts`, `goods_receipt_items`.
- **Core Capabilities:** Status flow (`draft` → `sent` → `partially_received` → `received` / `cancelled`); partial GRN support; records received qty, rejected qty, unit cost variance; posts `purchase_receipt` movements to `stock_ledger`; updates weighted average cost.
- **Dependencies:** `suppliers`, `inventory`, `stock_ledger`, `branches`, `audit_logs`.

---

## Tier 5: Reservations, Delivery & Operations

### 28. Reservations (`reservations`)
- **Purpose:** Advance table booking management (staff-created and public online widget).
- **Key Entities:** `reservations`, `reservation_tables`.
- **Core Capabilities:** Real-time slot availability check against branch capacity, operating hours, and overlapping bookings; party size, guest preferences, deposit note (optional); status flow (`pending` → `confirmed` → `seated` / `completed` / `no_show` / `cancelled`); table assignment and conversion to live dining session.
- **Dependencies:** `branches`, `tables`, `customers`, `notifications`, `outbox`.

### 29. Waiting List (`waitlist`)
- **Purpose:** Walk-in digital queue management during peak hours.
- **Key Entities:** `waitlist_entries`.
- **Core Capabilities:** Queue position, estimated wait time, party size, guest phone/name; status flow (`waiting` → `notified` → `seated` / `expired` / `cancelled`); triggers SMS/WhatsApp/Email alert when table is ready.
- **Dependencies:** `branches`, `tables`, `customers`, `notifications`, `outbox`.

### 30. Delivery Management (`delivery`)
- **Purpose:** In-house delivery order dispatch and tracking.
- **Key Entities:** `deliveries`.
- **Core Capabilities:** Delivery address snapshot, delivery fee (paise), estimated prep/ETA, status flow (`pending` → `assigned` → `picked_up` → `in_transit` → `delivered` / `failed`), OTP/confirmation note on drop-off. *Third-party aggregator APIs: Needs Human Confirmation (Q-05).*
- **Dependencies:** `orders`, `customers`, `couriers`, `outbox`.

### 31. Courier Management (`couriers`)
- **Purpose:** Rider/courier roster and availability tracking.
- **Key Entities:** `couriers`.
- **Core Capabilities:** Internal rider profiles (name, phone, vehicle type, linked `user_id` optional), status (`available`, `busy`, `offline`), active delivery count, shift integration.
- **Dependencies:** `branches`, `staff`.

### 32. Reports and Analytics (`reports`)
- **Purpose:** Financial, operational, tax, inventory, and multi-branch reporting.
- **Key Entities:** Reads domain tables + optional `daily_sales_summaries` (materialized rollup table populated nightly/on-demand).
- **Core Capabilities:** Sales by day/hour/channel/branch/category/product; tax summary (CGST/SGST components); payment method breakdown; discount/void/refund audit report; food cost & margin report; stock valuation & wastage; staff shift cash variance; CSV export (streaming, permission-gated).
- **Dependencies:** `orders`, `payments`, `refunds`, `inventory`, `stock_ledger`, `staff_shifts`, `branches`.

### 33. Staff Shifts (`staff_shifts`)
- **Purpose:** Employee shift scheduling, clock-in/out, and POS cash drawer reconciliation.
- **Key Entities:** `staff_shifts`, `cash_drawer_sessions`, `cash_drawer_movements`.
- **Core Capabilities:** Scheduled vs. actual clock-in/out, break logs, opening float (paise), cash-in/out drops, expected vs. counted closing cash, variance recording and manager sign-off.
- **Dependencies:** `branches`, `staff`, `payments`, `audit_logs`.

### 34. Notifications (`notifications`)
- **Purpose:** Unified in-app and external notification delivery hub.
- **Key Entities:** `notifications`, `notification_templates`, `notification_delivery_logs`.
- **Core Capabilities:** In-app notifications pushed via WebSocket (call waiter, low stock, new QR order, PO approved); external email/SMS/WhatsApp dispatched asynchronously by `worker` with retry tracking and tenant opt-in rules. *Provider selection: Needs Human Confirmation (Q-04).*
- **Dependencies:** `tenants`, `branches`, `outbox`.

---

## Tier 6: Enterprise, SaaS & Platform Services

### 35. Restaurant Groups (`restaurant_groups`)
- **Purpose:** Logical parent grouping for multi-brand or multi-entity restaurant operators.
- **Key Entities:** `restaurant_groups`, `restaurant_group_members`.
- **Core Capabilities:** Group multiple tenants (or sister legal entities) for consolidated executive reporting without breaking per-tenant operational isolation. *Scope confirmation: Needs Human Confirmation (Q-07).*
- **Dependencies:** `tenants`, `reports`, `audit_logs`.

### 36. SaaS Subscriptions (`subscriptions`)
- **Purpose:** CafeOS commercial billing, plans, feature entitlements, and branch limits.
- **Key Entities:** `subscription_plans`, `subscriptions`, `subscription_invoices`, `subscription_payments`, `webhook_events` (`source='razorpay_platform'`).
- **Core Capabilities:** Plan catalog (Starter, Growth, Enterprise); limits (`max_branches`, `max_staff`, `features` JSONB); trial lifecycle; upgrades/downgrades via **CafeOS Platform Razorpay credentials** (strictly isolated from tenant Razorpay); invoice records in paise; grace period & read-only enforcement on `past_due`/`suspended`. *Pricing model: Needs Human Confirmation (Q-09).*
- **Dependencies:** `tenants`, `outbox`, `audit_logs`, `notifications`.

### 37. CafeOS Platform Administration (`platform_admin`)
- **Purpose:** Internal operator console for CafeOS staff to manage the entire SaaS platform.
- **Key Entities:** Reads/manages `tenants`, `subscription_plans`, `subscriptions`, `audit_logs`, `system_announcements`.
- **Core Capabilities:** Tenant onboarding/suspension/reactivation, plan management, billing overrides/trial extensions, platform-level health & aggregate usage metrics (no routine access to tenant customer PII or Razorpay secrets), impersonation disabled by default (or strictly logged read-only break-glass requiring ticket ID — see SECURITY_ARCHITECTURE).
- **Dependencies:** `tenants`, `subscriptions`, `audit_logs`, `reports`.

### 38. Audit Logs (`audit_logs`)
- **Purpose:** Immutable, append-only compliance and security ledger.
- **Key Entities:** `audit_logs`.
- **Core Capabilities:** Captures actor (`user_id`, `role_codes`, `ip`, `user_agent`), `tenant_id`, `branch_id`, `action`, `resource_type`, `resource_id`, `before_snapshot` (secrets redacted), `after_snapshot` (secrets redacted), `request_id`, UTC timestamp. No `UPDATE`/`DELETE` granted to application DB role.
- **Dependencies:** `core` only (leaf service callable by all modules).

### 39. Localization and Currency (`localization`)
- **Purpose:** Multi-language labels, date/time formatting, and currency configuration.
- **Key Entities:** `tenant_localization_settings`, `translations` (catalog item/category localized names/descriptions).
- **Core Capabilities:** Locale code (`en-IN`, `hi-IN`, etc.), IANA timezone (default `Asia/Kolkata`), currency code (default `INR`, minor unit exponent `2` = paise), localized menu names for QR ordering. *Active launch currencies: Needs Human Confirmation (Q-08).*
- **Dependencies:** `tenants`, `categories`, `products`.

### 40. File and Image Management (`files`)
- **Purpose:** Secure upload, validation, storage abstraction, and delivery of menu images, logos, and invoice PDFs.
- **Key Entities:** `files`.
- **Core Capabilities:** Allowlisted MIME types (`image/jpeg`, `image/png`, `image/webp`, `application/pdf`), magic-byte content sniffing, max size limits (5 MB images, 10 MB PDFs), image re-encoding to strip EXIF/malicious payloads, UUID-based non-predictable object keys scoped by `tenant_id/`, storage adapter interface (`LocalVolumeAdapter` for Phase 1 → `S3CompatibleAdapter` for Phase 3), signed URLs for private files (e.g., invoices).
- **Dependencies:** `tenants`, `audit_logs`.
