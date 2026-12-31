# CafeOS — Database Schema Specification

> **Version:** 1.0 | **Status:** Draft — Awaiting Human Approval  
> **Engine:** PostgreSQL 16 | **ORM:** SQLAlchemy 2.x | **Migrations:** Alembic (post-approval)  
> **Total Entities:** **64 tables** (plus RLS policies and composite tenant keys)

---

## 1. Global Schema Conventions

1. **Primary Keys:** `id UUID PRIMARY KEY DEFAULT gen_random_uuid()` (or application-generated UUIDv7 for index locality — see ADR-004).
2. **Tenant Isolation:** Every tenant-owned table includes `tenant_id UUID NOT NULL REFERENCES tenants(id)`. Branch-scoped tables also include `branch_id UUID NOT NULL`.
3. **Composite Tenant FKs:** Parent tenant-owned tables define `UNIQUE (tenant_id, id)` so child foreign keys use `FOREIGN KEY (tenant_id, parent_id) REFERENCES parent(tenant_id, id)` — making cross-tenant FK links mathematically impossible.
4. **Monetary Values:** Always `BIGINT` stored in **integer paise** (`100 paise = ₹1.00`). Suffix `_paise`. Never `FLOAT`/`DOUBLE`.
5. **Quantities:** `NUMERIC(14, 3)` for inventory/recipe quantities (e.g., `0.250` kg, `150.000` ml). Integer `INTEGER` for discrete order item counts.
6. **Rates / Percentages:** `INTEGER` in **basis points** (`100 bps = 1.00%`, e.g., `250 = 2.5%` CGST).
7. **Timestamps:** `TIMESTAMPTZ NOT NULL DEFAULT NOW()` in UTC. Standard audit columns: `created_at`, `updated_at`. Soft delete (`deleted_at TIMESTAMPTZ NULL`) only on master catalog/staff entities; financial/ledger tables are **append-only / immutable**.
8. **PostgreSQL RLS Template:** Applied to all tenant-scoped tables:
   ```sql
   ALTER TABLE <table_name> ENABLE ROW LEVEL SECURITY;
   ALTER TABLE <table_name> FORCE ROW LEVEL SECURITY;
   CREATE POLICY tenant_isolation ON <table_name>
     USING (
       current_setting('app.current_bypass_rls', true) = 'true'
       OR tenant_id = NULLIF(current_setting('app.current_tenant_id', true), '')::uuid
     )
     WITH CHECK (
       current_setting('app.current_bypass_rls', true) = 'true'
       OR tenant_id = NULLIF(current_setting('app.current_tenant_id', true), '')::uuid
     );
   ```
   *(App DB user does NOT hold `SUPERUSER` or `BYPASSRLS`.)*

---

## 2. Domain 1: Tenancy, Identity, RBAC & Settings (15 Tables)

| # | Table | Key Columns & Types | Constraints & Indexes | RLS |
|---|---|---|---|---|
| 1 | `restaurant_groups` | `id`, `name VARCHAR(150)`, `owner_email VARCHAR(255)`, `status VARCHAR(24)` | PK(`id`) | Platform |
| 2 | `restaurant_group_members` | `id`, `group_id FK`, `tenant_id FK`, `created_at` | UNIQUE(`group_id`, `tenant_id`) | Platform |
| 3 | `tenants` | `id`, `slug VARCHAR(80)`, `legal_name VARCHAR(200)`, `display_name VARCHAR(150)`, `tax_id VARCHAR(32)`, `status VARCHAR(24)`, `default_currency CHAR(3)`, `timezone VARCHAR(64)`, `created_at`, `updated_at` | UNIQUE(`slug`), CHECK status IN (`trial`,`active`,`past_due`,`suspended`,`archived`) | Self/Platform |
| 4 | `branches` | `id`, `tenant_id FK`, `code VARCHAR(32)`, `name VARCHAR(150)`, `slug VARCHAR(100)`, `branch_type VARCHAR(24)`, `address_json JSONB`, `phone VARCHAR(32)`, `receipt_prefix VARCHAR(16)`, `is_active BOOL`, `deleted_at` | UNIQUE(`tenant_id`,`id`), UNIQUE(`tenant_id`,`code`), UNIQUE(`slug`) | Yes |
| 5 | `branch_operating_hours` | `id`, `tenant_id`, `branch_id`, `day_of_week SMALLINT`, `open_time TIME`, `close_time TIME`, `is_closed BOOL` | UNIQUE(`branch_id`,`day_of_week`), composite FK(`tenant_id`,`branch_id`) | Yes |
| 6 | `users` | `id`, `tenant_id NULL FK`, `email VARCHAR(255)`, `phone VARCHAR(32)`, `full_name VARCHAR(150)`, `password_hash TEXT`, `pos_pin_hash TEXT NULL`, `is_platform_admin BOOL`, `status VARCHAR(24)`, `last_login_at` | UNIQUE(`tenant_id`,`id`), partial UNIQUE(`email`) WHERE `tenant_id IS NULL`, UNIQUE(`tenant_id`,`email`) WHERE `tenant_id IS NOT NULL` | Yes (NULL for platform) |
| 7 | `user_sessions` | `id`, `tenant_id NULL`, `user_id FK`, `family_id UUID`, `refresh_token_hash CHAR(64)`, `device_info JSONB`, `ip_address INET`, `expires_at`, `revoked_at` | UNIQUE(`refresh_token_hash`), IDX(`user_id`,`revoked_at`), IDX(`family_id`) | Yes |
| 8 | `password_reset_tokens` | `id`, `user_id FK`, `token_hash CHAR(64)`, `expires_at`, `used_at` | UNIQUE(`token_hash`) | Platform |
| 9 | `user_branch_assignments` | `id`, `tenant_id`, `user_id`, `branch_id`, `is_primary BOOL` | UNIQUE(`user_id`,`branch_id`), composite FKs | Yes |
| 10 | `permissions` | `id`, `code VARCHAR(80)`, `module VARCHAR(50)`, `description TEXT` | UNIQUE(`code`) | Global RO |
| 11 | `roles` | `id`, `tenant_id NULL`, `code VARCHAR(50)`, `name VARCHAR(100)`, `is_system BOOL` | UNIQUE(`tenant_id`,`code`) NULLS NOT DISTINCT | Yes (system RO) |
| 12 | `role_permissions` | `id`, `role_id FK`, `permission_id FK` | UNIQUE(`role_id`,`permission_id`) | Via role |
| 13 | `user_roles` | `id`, `tenant_id`, `user_id`, `role_id`, `branch_id NULL` | UNIQUE(`user_id`,`role_id`,`branch_id`) NULLS NOT DISTINCT | Yes |
| 14 | `tenant_settings` | `tenant_id PK FK`, `service_charge_bps INT`, `allow_negative_stock BOOL`, `auto_accept_qr BOOL`, `require_qr_pin BOOL`, `stock_deduction_stage VARCHAR(24)`, `rounding_mode VARCHAR(24)`, `locale VARCHAR(16)`, `settings_json JSONB` | PK(`tenant_id`) | Yes |
| 15 | `branch_settings` | `branch_id PK FK`, `tenant_id`, `overrides_json JSONB`, `printer_config_json JSONB`, `invoice_footer TEXT` | Composite FK(`tenant_id`,`branch_id`) | Yes |

---

## 3. Domain 2: Catalog, Pricing, Files & Localization (11 Tables)

| # | Table | Key Columns & Types | Constraints & Indexes | RLS |
|---|---|---|---|---|
| 16 | `files` | `id`, `tenant_id NULL`, `purpose VARCHAR(40)`, `storage_key TEXT`, `mime_type VARCHAR(80)`, `size_bytes BIGINT`, `sha256 CHAR(64)`, `is_public BOOL`, `created_by UUID` | UNIQUE(`storage_key`), IDX(`tenant_id`,`purpose`) | Yes |
| 17 | `categories` | `id`, `tenant_id`, `parent_id NULL`, `name VARCHAR(120)`, `description TEXT`, `image_file_id NULL`, `default_station VARCHAR(16)`, `sort_order INT`, `available_from TIME NULL`, `available_to TIME NULL`, `is_active BOOL`, `deleted_at` | UNIQUE(`tenant_id`,`id`), IDX(`tenant_id`,`sort_order`) | Yes |
| 18 | `tax_profiles` | `id`, `tenant_id`, `name VARCHAR(100)`, `is_tax_inclusive BOOL`, `is_default BOOL`, `is_active BOOL` | UNIQUE(`tenant_id`,`id`), partial UNIQUE(`tenant_id`) WHERE `is_default` | Yes |
| 19 | `tax_components` | `id`, `tenant_id`, `tax_profile_id`, `name VARCHAR(50)`, `rate_bps INT`, `code VARCHAR(24)` | Composite FK(`tenant_id`,`tax_profile_id`) | Yes |
| 20 | `products` | `id`, `tenant_id`, `category_id`, `tax_profile_id`, `sku VARCHAR(64)`, `name VARCHAR(150)`, `description TEXT`, `base_price_paise BIGINT`, `prep_station VARCHAR(16)`, `prep_time_min SMALLINT`, `dietary_tags TEXT[]`, `allergens TEXT[]`, `image_file_id NULL`, `is_active BOOL`, `sort_order INT`, `deleted_at` | UNIQUE(`tenant_id`,`id`), CHECK `base_price_paise >= 0`, IDX(`tenant_id`,`category_id`,`is_active`) | Yes |
| 21 | `product_variants` | `id`, `tenant_id`, `product_id`, `sku VARCHAR(64)`, `name VARCHAR(100)`, `price_paise BIGINT`, `is_default BOOL`, `is_active BOOL`, `sort_order INT` | UNIQUE(`tenant_id`,`id`), CHECK `price_paise >= 0`, IDX(`product_id`) | Yes |
| 22 | `branch_product_overrides` | `id`, `tenant_id`, `branch_id`, `product_id`, `override_price_paise BIGINT NULL`, `is_available BOOL`, `unavailable_reason VARCHAR(120)` | UNIQUE(`branch_id`,`product_id`), composite FKs | Yes |
| 23 | `modifier_groups` | `id`, `tenant_id`, `name VARCHAR(100)`, `min_select SMALLINT`, `max_select SMALLINT`, `is_required BOOL`, `is_active BOOL` | UNIQUE(`tenant_id`,`id`), CHECK `max_select >= min_select` | Yes |
| 24 | `modifier_options` | `id`, `tenant_id`, `modifier_group_id`, `name VARCHAR(100)`, `price_delta_paise BIGINT`, `is_default BOOL`, `is_active BOOL`, `sort_order INT` | UNIQUE(`tenant_id`,`id`), composite FK(`tenant_id`,`modifier_group_id`) | Yes |
| 25 | `product_modifier_groups` | `id`, `tenant_id`, `product_id`, `modifier_group_id`, `sort_order INT` | UNIQUE(`product_id`,`modifier_group_id`) | Yes |
| 26 | `discounts` | `id`, `tenant_id`, `code VARCHAR(40) NULL`, `name VARCHAR(120)`, `discount_type VARCHAR(16)`, `value BIGINT`, `max_discount_paise BIGINT NULL`, `min_order_paise BIGINT`, `valid_from`, `valid_to`, `is_active BOOL` | UNIQUE(`tenant_id`,`code`) WHERE `code IS NOT NULL` | Yes |
| 27 | `translations` | `id`, `tenant_id`, `entity_type VARCHAR(40)`, `entity_id UUID`, `locale VARCHAR(16)`, `field_name VARCHAR(40)`, `translated_text TEXT` | UNIQUE(`tenant_id`,`entity_type`,`entity_id`,`locale`,`field_name`) | Yes |

*(Note: table numbering above reaches 27 — total counts below reflect exact row numbering.)*

---

## 4. Domain 3: Floor, Tables, Orders, KDS/BDS & Waiter (14 Tables)

| # | Table | Key Columns & Types | Constraints & Indexes | RLS |
|---|---|---|---|---|
| 28 | `floors` | `id`, `tenant_id`, `branch_id`, `name VARCHAR(80)`, `sort_order INT`, `is_active BOOL` | UNIQUE(`tenant_id`,`id`), composite FK(`tenant_id`,`branch_id`) | Yes |
| 29 | `table_groups` | `id`, `tenant_id`, `branch_id`, `name VARCHAR(80)` | UNIQUE(`tenant_id`,`id`) | Yes |
| 30 | `dining_tables` | `id`, `tenant_id`, `branch_id`, `floor_id`, `table_group_id NULL`, `code VARCHAR(24)`, `capacity SMALLINT`, `shape VARCHAR(16)`, `pos_x INT`, `pos_y INT`, `width INT`, `height INT`, `status VARCHAR(24)`, `current_order_id NULL`, `is_active BOOL` | UNIQUE(`tenant_id`,`id`), UNIQUE(`branch_id`,`code`), IDX(`branch_id`,`status`) | Yes |
| 31 | `table_qr_tokens` | `id`, `tenant_id`, `branch_id`, `table_id`, `token_hash CHAR(64)`, `pin_hash TEXT NULL`, `pin_expires_at NULL`, `is_active BOOL`, `rotated_at`, `revoked_at` | UNIQUE(`token_hash`), partial UNIQUE(`table_id`) WHERE `is_active` | Yes |
| 32 | `guest_sessions` | `id`, `tenant_id`, `branch_id`, `table_id`, `qr_token_id`, `session_token_hash CHAR(64)`, `expires_at`, `ip_address INET`, `revoked_at` | UNIQUE(`session_token_hash`), IDX(`table_id`,`expires_at`) | Yes |
| 33 | `table_assignments` | `id`, `tenant_id`, `branch_id`, `table_id`, `user_id`, `assigned_at`, `released_at NULL` | partial UNIQUE(`table_id`) WHERE `released_at IS NULL` | Yes |
| 34 | `service_requests` | `id`, `tenant_id`, `branch_id`, `table_id`, `guest_session_id NULL`, `request_type VARCHAR(32)`, `status VARCHAR(24)`, `note TEXT`, `handled_by NULL`, `handled_at NULL` | IDX(`branch_id`,`status`,`created_at`) | Yes |
| 35 | `customers` | `id`, `tenant_id`, `full_name VARCHAR(150)`, `phone VARCHAR(32)`, `email VARCHAR(255) NULL`, `notes TEXT`, `marketing_opt_in BOOL`, `visit_count INT`, `lifetime_spend_paise BIGINT`, `deleted_at` | UNIQUE(`tenant_id`,`id`), UNIQUE(`tenant_id`,`phone`) WHERE `deleted_at IS NULL` | Yes |
| 36 | `customer_addresses` | `id`, `tenant_id`, `customer_id`, `label VARCHAR(40)`, `address_line TEXT`, `landmark TEXT`, `postal_code VARCHAR(16)`, `is_default BOOL` | Composite FK(`tenant_id`,`customer_id`) | Yes |
| 37 | `order_sequences` | `branch_id`, `seq_date DATE`, `last_number INT`, `tenant_id` | PK(`branch_id`,`seq_date`) | Yes |
| 38 | `orders` | `id`, `tenant_id`, `branch_id`, `order_number VARCHAR(32)`, `channel VARCHAR(24)`, `order_type VARCHAR(24)`, `status VARCHAR(24)`, `payment_status VARCHAR(24)`, `table_id NULL`, `customer_id NULL`, `guest_session_id NULL`, `created_by_user_id NULL`, `subtotal_paise BIGINT`, `discount_paise BIGINT`, `tax_paise BIGINT`, `service_charge_paise BIGINT`, `delivery_fee_paise BIGINT`, `rounding_paise BIGINT`, `total_paise BIGINT`, `paid_paise BIGINT`, `tax_breakdown_json JSONB`, `currency CHAR(3)`, `notes TEXT`, `cancel_reason TEXT`, `cancelled_by NULL`, `placed_at`, `completed_at`, `created_at`, `updated_at` | UNIQUE(`tenant_id`,`id`), UNIQUE(`branch_id`,`order_number`), IDX(`branch_id`,`status`,`created_at` DESC), IDX(`table_id`,`status`) | Yes |
| 39 | `order_items` | `id`, `tenant_id`, `order_id`, `product_id NULL`, `variant_id NULL`, `product_name_snapshot VARCHAR(150)`, `variant_name_snapshot VARCHAR(100) NULL`, `prep_station VARCHAR(16)`, `unit_price_paise BIGINT`, `quantity INT`, `modifiers_total_paise BIGINT`, `discount_paise BIGINT`, `tax_paise BIGINT`, `line_total_paise BIGINT`, `tax_snapshot_json JSONB`, `status VARCHAR(24)`, `special_instructions TEXT`, `created_at`, `updated_at` | UNIQUE(`tenant_id`,`id`), IDX(`order_id`,`status`), CHECK `quantity > 0` | Yes |
| 40 | `order_item_modifiers` | `id`, `tenant_id`, `order_item_id`, `modifier_option_id NULL`, `group_name_snapshot VARCHAR(100)`, `option_name_snapshot VARCHAR(100)`, `price_delta_paise BIGINT`, `quantity INT` | Composite FK(`tenant_id`,`order_item_id`) | Yes |
| 41 | `order_status_history` | `id`, `tenant_id`, `order_id`, `from_status VARCHAR(24) NULL`, `to_status VARCHAR(24)`, `changed_by_user_id NULL`, `reason TEXT`, `created_at` | IDX(`order_id`,`created_at`) — **append-only** | Yes |
| 42 | `order_item_status_history` | `id`, `tenant_id`, `order_item_id`, `from_status VARCHAR(24) NULL`, `to_status VARCHAR(24)`, `changed_by_user_id NULL`, `created_at` | IDX(`order_item_id`,`created_at`) — **append-only** | Yes |
| 43 | `preparation_tickets` | `id`, `tenant_id`, `branch_id`, `order_id`, `station VARCHAR(16)`, `ticket_number VARCHAR(32)`, `status VARCHAR(24)`, `started_at NULL`, `ready_at NULL`, `bumped_at NULL`, `created_at` | UNIQUE(`tenant_id`,`id`), IDX(`branch_id`,`station`,`status`,`created_at`) | Yes |
| 44 | `preparation_ticket_items` | `id`, `tenant_id`, `ticket_id`, `order_item_id`, `status VARCHAR(24)`, `updated_at` | UNIQUE(`ticket_id`,`order_item_id`) | Yes |

---

## 5. Domain 4: Tenant Payments, Refunds & Webhooks (5 Tables)

| # | Table | Key Columns & Types | Constraints & Indexes | RLS |
|---|---|---|---|---|
| 45 | `razorpay_tenant_configs` | `id`, `tenant_id UNIQUE`, `key_id_enc TEXT`, `key_secret_enc TEXT`, `webhook_secret_enc TEXT`, `key_version SMALLINT`, `mode VARCHAR(16)`, `is_active BOOL`, `verified_at NULL`, `updated_by` | UNIQUE(`tenant_id`), CHECK `mode IN ('test','live')` | Yes |
| 46 | `payments` | `id`, `tenant_id`, `branch_id`, `order_id`, `method VARCHAR(24)`, `provider VARCHAR(24)`, `status VARCHAR(24)`, `amount_paise BIGINT`, `refunded_paise BIGINT`, `currency CHAR(3)`, `provider_order_id VARCHAR(120) NULL`, `provider_payment_id VARCHAR(120) NULL`, `tendered_paise BIGINT NULL`, `change_paise BIGINT NULL`, `captured_at NULL`, `recorded_by NULL`, `created_at` | UNIQUE(`tenant_id`,`id`), partial UNIQUE(`provider`,`provider_payment_id`) WHERE `provider_payment_id IS NOT NULL`, CHECK `amount_paise > 0`, CHECK `refunded_paise <= amount_paise` | Yes |
| 47 | `payment_transactions` | `id`, `tenant_id`, `payment_id`, `tx_type VARCHAR(24)`, `status VARCHAR(24)`, `provider_ref VARCHAR(120)`, `raw_summary_json JSONB`, `created_at` | IDX(`payment_id`,`created_at`) — **append-only** | Yes |
| 48 | `refunds` | `id`, `tenant_id`, `branch_id`, `payment_id`, `order_id`, `amount_paise BIGINT`, `status VARCHAR(24)`, `reason TEXT`, `provider_refund_id VARCHAR(120) NULL`, `requested_by`, `approved_by NULL`, `processed_at NULL`, `created_at` | UNIQUE(`tenant_id`,`id`), CHECK `amount_paise > 0`, IDX(`payment_id`) | Yes |
| 49 | `webhook_events` | `id`, `source VARCHAR(32)`, `tenant_id NULL`, `provider_event_id VARCHAR(120)`, `event_type VARCHAR(80)`, `signature_valid BOOL`, `payload_json JSONB`, `status VARCHAR(24)`, `attempts INT`, `last_error TEXT`, `received_at`, `processed_at NULL` | UNIQUE(`source`,`provider_event_id`), IDX(`status`,`received_at`) | Platform/Worker |

---

## 6. Domain 5: Inventory, Recipes, Suppliers & POs (9 Tables)

| # | Table | Key Columns & Types | Constraints & Indexes | RLS |
|---|---|---|---|---|
| 50 | `inventory_items` | `id`, `tenant_id`, `sku VARCHAR(64)`, `name VARCHAR(150)`, `base_unit VARCHAR(16)`, `reorder_level NUMERIC(14,3)`, `par_level NUMERIC(14,3)`, `avg_cost_paise BIGINT`, `is_active BOOL`, `deleted_at` | UNIQUE(`tenant_id`,`id`), UNIQUE(`tenant_id`,`sku`) WHERE `deleted_at IS NULL` | Yes |
| 51 | `branch_inventory_balances` | `id`, `tenant_id`, `branch_id`, `inventory_item_id`, `qty_on_hand NUMERIC(14,3)`, `version INT`, `updated_at` | UNIQUE(`branch_id`,`inventory_item_id`), composite FKs | Yes |
| 52 | `stock_movements` | `id`, `tenant_id`, `branch_id`, `inventory_item_id`, `movement_type VARCHAR(32)`, `qty_delta NUMERIC(14,3)`, `balance_after NUMERIC(14,3)`, `unit_cost_paise BIGINT`, `reference_type VARCHAR(40)`, `reference_id UUID NULL`, `note TEXT`, `created_by NULL`, `created_at` | IDX(`branch_id`,`inventory_item_id`,`created_at` DESC), IDX(`reference_type`,`reference_id`) — **append-only** | Yes |
| 53 | `recipes` | `id`, `tenant_id`, `product_id`, `variant_id NULL`, `version INT`, `is_active BOOL`, `notes TEXT` | UNIQUE(`tenant_id`,`id`), partial UNIQUE(`product_id`,`variant_id`) WHERE `is_active` | Yes |
| 54 | `recipe_items` | `id`, `tenant_id`, `recipe_id`, `inventory_item_id`, `qty_required NUMERIC(14,3)`, `waste_factor_bps INT` | UNIQUE(`recipe_id`,`inventory_item_id`), CHECK `qty_required > 0` | Yes |
| 55 | `suppliers` | `id`, `tenant_id`, `name VARCHAR(150)`, `contact_name VARCHAR(120)`, `phone VARCHAR(32)`, `email VARCHAR(255)`, `tax_id VARCHAR(32)`, `payment_terms_days SMALLINT`, `is_active BOOL`, `deleted_at` | UNIQUE(`tenant_id`,`id`) | Yes |
| 56 | `supplier_items` | `id`, `tenant_id`, `supplier_id`, `inventory_item_id`, `supplier_sku VARCHAR(64)`, `unit_cost_paise BIGINT`, `lead_time_days SMALLINT` | UNIQUE(`supplier_id`,`inventory_item_id`) | Yes |
| 57 | `purchase_orders` | `id`, `tenant_id`, `branch_id`, `supplier_id`, `po_number VARCHAR(32)`, `status VARCHAR(24)`, `total_paise BIGINT`, `expected_date DATE NULL`, `created_by`, `created_at`, `updated_at` | UNIQUE(`tenant_id`,`id`), UNIQUE(`tenant_id`,`po_number`) | Yes |
| 58 | `purchase_order_items` | `id`, `tenant_id`, `purchase_order_id`, `inventory_item_id`, `qty_ordered NUMERIC(14,3)`, `qty_received NUMERIC(14,3)`, `unit_cost_paise BIGINT` | Composite FK(`tenant_id`,`purchase_order_id`) | Yes |
| 59 | `goods_receipts` | `id`, `tenant_id`, `branch_id`, `purchase_order_id`, `grn_number VARCHAR(32)`, `received_by`, `received_at`, `notes TEXT` | UNIQUE(`tenant_id`,`id`), UNIQUE(`tenant_id`,`grn_number`) | Yes |
| 60 | `goods_receipt_items` | `id`, `tenant_id`, `goods_receipt_id`, `po_item_id`, `inventory_item_id`, `qty_accepted NUMERIC(14,3)`, `qty_rejected NUMERIC(14,3)`, `unit_cost_paise BIGINT` | Composite FK(`tenant_id`,`goods_receipt_id`) | Yes |

---

## 7. Domain 6: Reservations, Delivery, Shifts, SaaS & Infra (16 Tables)

| # | Table | Key Columns & Types | Constraints & Indexes | RLS |
|---|---|---|---|---|
| 61 | `reservations` | `id`, `tenant_id`, `branch_id`, `customer_id NULL`, `guest_name VARCHAR(150)`, `guest_phone VARCHAR(32)`, `party_size SMALLINT`, `reserved_for TIMESTAMPTZ`, `duration_min SMALLINT`, `status VARCHAR(24)`, `notes TEXT`, `created_at` | IDX(`branch_id`,`reserved_for`,`status`) | Yes |
| 62 | `reservation_tables` | `id`, `tenant_id`, `reservation_id`, `table_id` | UNIQUE(`reservation_id`,`table_id`) | Yes |
| 63 | `waitlist_entries` | `id`, `tenant_id`, `branch_id`, `customer_id NULL`, `guest_name VARCHAR(150)`, `guest_phone VARCHAR(32)`, `party_size SMALLINT`, `status VARCHAR(24)`, `estimated_wait_min SMALLINT`, `notified_at NULL`, `created_at` | IDX(`branch_id`,`status`,`created_at`) | Yes |
| 64 | `couriers` | `id`, `tenant_id`, `branch_id`, `user_id NULL`, `name VARCHAR(120)`, `phone VARCHAR(32)`, `vehicle_type VARCHAR(24)`, `status VARCHAR(24)`, `is_active BOOL` | UNIQUE(`tenant_id`,`id`) | Yes |
| 65 | `deliveries` | `id`, `tenant_id`, `branch_id`, `order_id UNIQUE`, `courier_id NULL`, `address_snapshot_json JSONB`, `status VARCHAR(24)`, `fee_paise BIGINT`, `assigned_at NULL`, `delivered_at NULL` | UNIQUE(`order_id`), IDX(`branch_id`,`status`) | Yes |
| 66 | `staff_shifts` | `id`, `tenant_id`, `branch_id`, `user_id`, `scheduled_start`, `scheduled_end`, `clock_in_at NULL`, `clock_out_at NULL`, `status VARCHAR(24)` | IDX(`branch_id`,`user_id`,`scheduled_start`) | Yes |
| 67 | `cash_drawer_sessions` | `id`, `tenant_id`, `branch_id`, `shift_id NULL`, `opened_by`, `opening_float_paise BIGINT`, `expected_cash_paise BIGINT`, `counted_cash_paise BIGINT NULL`, `variance_paise BIGINT NULL`, `status VARCHAR(16)`, `opened_at`, `closed_at NULL` | IDX(`branch_id`,`status`) | Yes |
| 68 | `cash_drawer_movements` | `id`, `tenant_id`, `drawer_session_id`, `movement_type VARCHAR(24)`, `amount_paise BIGINT`, `reason TEXT`, `created_by`, `created_at` | IDX(`drawer_session_id`) — **append-only** | Yes |
| 69 | `subscription_plans` | `id`, `code VARCHAR(40) UNIQUE`, `name VARCHAR(100)`, `price_paise BIGINT`, `billing_interval VARCHAR(16)`, `max_branches INT`, `max_staff INT`, `features_json JSONB`, `razorpay_plan_id VARCHAR(120) NULL`, `is_active BOOL` | UNIQUE(`code`) | Global RO |
| 70 | `subscriptions` | `id`, `tenant_id`, `plan_id`, `status VARCHAR(24)`, `razorpay_subscription_id VARCHAR(120) NULL`, `current_period_start`, `current_period_end`, `grace_until NULL`, `cancel_at_period_end BOOL`, `created_at` | partial UNIQUE(`tenant_id`) WHERE `status IN ('trial','active','past_due')` | Yes |
| 71 | `subscription_invoices` | `id`, `tenant_id`, `subscription_id`, `invoice_number VARCHAR(40) UNIQUE`, `amount_paise BIGINT`, `tax_paise BIGINT`, `total_paise BIGINT`, `status VARCHAR(24)`, `issued_at`, `paid_at NULL` | UNIQUE(`invoice_number`) | Yes |
| 72 | `subscription_payments` | `id`, `tenant_id`, `invoice_id`, `razorpay_payment_id VARCHAR(120) UNIQUE`, `amount_paise BIGINT`, `status VARCHAR(24)`, `paid_at` | UNIQUE(`razorpay_payment_id`) — **isolated from tenant `payments`** | Yes |
| 73 | `notifications` | `id`, `tenant_id`, `branch_id NULL`, `recipient_user_id NULL`, `channel VARCHAR(24)`, `event_type VARCHAR(60)`, `title VARCHAR(160)`, `body TEXT`, `payload_json JSONB`, `read_at NULL`, `status VARCHAR(24)`, `created_at` | IDX(`recipient_user_id`,`read_at`,`created_at` DESC) | Yes |
| 74 | `audit_logs` | `id`, `tenant_id NULL`, `branch_id NULL`, `actor_user_id NULL`, `actor_role VARCHAR(50)`, `action VARCHAR(80)`, `resource_type VARCHAR(60)`, `resource_id UUID NULL`, `before_json JSONB`, `after_json JSONB`, `ip_address INET`, `request_id VARCHAR(64)`, `created_at` | IDX(`tenant_id`,`created_at` DESC), IDX(`resource_type`,`resource_id`) — **append-only (no UPDATE/DELETE grant)** | Yes |
| 75 | `outbox_events` | `id`, `tenant_id NULL`, `branch_id NULL`, `event_type VARCHAR(80)`, `aggregate_type VARCHAR(40)`, `aggregate_id UUID`, `payload_json JSONB`, `status VARCHAR(16)`, `attempts INT`, `available_at`, `published_at NULL`, `created_at` | partial IDX(`available_at`) WHERE `status='pending'` | Platform/Worker |
| 76 | `idempotency_keys` | `id`, `tenant_id NULL`, `scope_key VARCHAR(120)`, `idempotency_key VARCHAR(128)`, `request_hash CHAR(64)`, `response_status SMALLINT`, `response_body_json JSONB`, `expires_at`, `created_at` | UNIQUE(`tenant_id`,`scope_key`,`idempotency_key`) NULLS NOT DISTINCT | Yes |

*(Total exact table count: **76 tables** — complete relational coverage of all 40 modules, including SaaS billing isolation, append-only ledgers, and transactional outbox. Note: `DATABASE_ERD.md` summarizes core visual relationships; this schema table is the authoritative count.)*
