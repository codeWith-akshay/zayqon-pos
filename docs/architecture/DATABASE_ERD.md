# CafeOS — Database Entity-Relationship Diagrams (ERD)

> **Version:** 1.0 | **Status:** Draft — Awaiting Human Approval  
> **Database:** PostgreSQL 16 (Single shared database, shared schema, RLS-enforced multi-tenancy)

Due to the breadth of CafeOS (**76 tables** across 6 domains), the ERD is split into 6 clean domain diagrams using supported Mermaid `erDiagram` syntax.

---

## 1. Tenancy, Identity, RBAC & Subscriptions

```mermaid
erDiagram
    restaurant_groups ||--o{ restaurant_group_members : contains
    tenants ||--o{ restaurant_group_members : joins
    tenants ||--o{ branches : owns
    tenants ||--o{ users : employs
    tenants ||--o{ roles : defines
    tenants ||--o| tenant_settings : configures
    branches ||--o| branch_settings : overrides
    branches ||--o{ branch_operating_hours : schedules
    users ||--o{ user_sessions : authenticates
    users ||--o{ user_branch_assignments : assigned
    branches ||--o{ user_branch_assignments : scopes
    users ||--o{ user_roles : holds
    roles ||--o{ user_roles : granted_to
    roles ||--o{ role_permissions : includes
    permissions ||--o{ role_permissions : maps
    subscription_plans ||--o{ subscriptions : defines
    tenants ||--o{ subscriptions : subscribes
    subscriptions ||--o{ subscription_invoices : bills
    subscription_invoices ||--o{ subscription_payments : settles
```

---

## 2. Catalog, Pricing & Localization

```mermaid
erDiagram
    tenants ||--o{ categories : owns
    categories ||--o{ categories : parent_of
    categories ||--o{ products : groups
    tax_profiles ||--o{ tax_components : contains
    tax_profiles ||--o{ products : taxes
    products ||--o{ product_variants : has
    products ||--o{ branch_product_overrides : overridden_per_branch
    branches ||--o{ branch_product_overrides : overrides
    products ||--o{ product_modifier_groups : attaches
    modifier_groups ||--o{ product_modifier_groups : attached_to
    modifier_groups ||--o{ modifier_options : offers
    files ||--o{ products : images
    files ||--o{ categories : images
    tenants ||--o{ discounts : offers
    tenants ||--o{ translations : localizes
```

---

## 3. Floor, Orders, KDS/BDS, Waiter & QR Sessions

```mermaid
erDiagram
    branches ||--o{ floors : contains
    floors ||--o{ dining_tables : places
    table_groups ||--o{ dining_tables : groups
    dining_tables ||--o{ table_qr_tokens : secures
    table_qr_tokens ||--o{ guest_sessions : mints
    dining_tables ||--o{ table_assignments : assigned
    dining_tables ||--o{ service_requests : raises
    branches ||--o{ orders : receives
    dining_tables ||--o{ orders : hosts
    customers ||--o{ orders : places
    guest_sessions ||--o{ orders : originates
    orders ||--o{ order_items : contains
    order_items ||--o{ order_item_modifiers : customizes
    orders ||--o{ order_status_history : logs
    order_items ||--o{ order_item_status_history : logs
    orders ||--o{ preparation_tickets : routes_to
    preparation_tickets ||--o{ preparation_ticket_items : tracks
```

---

## 4. Payments, Refunds & Webhooks

```mermaid
erDiagram
    tenants ||--o| razorpay_tenant_configs : stores_encrypted
    orders ||--o{ payments : paid_by
    payments ||--o{ payment_transactions : attempts
    payments ||--o{ refunds : refunded_by
    tenants ||--o{ webhook_events : receives
```

*(Note: `razorpay_tenant_configs` and `payments` are completely isolated from `subscription_payments`.)*

---

## 5. Inventory, Recipes, Suppliers & Purchase Orders

```mermaid
erDiagram
    tenants ||--o{ inventory_items : tracks
    branches ||--o{ branch_inventory_balances : stocks
    inventory_items ||--o{ branch_inventory_balances : balanced
    inventory_items ||--o{ stock_movements : records
    branches ||--o{ stock_movements : occurs_at
    products ||--o{ recipes : has
    product_variants ||--o{ recipes : overrides
    recipes ||--o{ recipe_items : consumes
    inventory_items ||--o{ recipe_items : ingredient
    suppliers ||--o{ supplier_items : supplies
    inventory_items ||--o{ supplier_items : sourced_from
    suppliers ||--o{ purchase_orders : receives
    purchase_orders ||--o{ purchase_order_items : orders
    purchase_orders ||--o{ goods_receipts : fulfilled_by
    goods_receipts ||--o{ goods_receipt_items : receives
```

---

## 6. Reservations, Waitlist, Delivery, Shifts & Platform Infrastructure

```mermaid
erDiagram
    branches ||--o{ reservations : books
    customers ||--o{ reservations : reserves
    reservations ||--o{ reservation_tables : allocates
    dining_tables ||--o{ reservation_tables : allocated_to
    branches ||--o{ waitlist_entries : queues
    orders ||--o| deliveries : dispatches
    couriers ||--o{ deliveries : delivers
    branches ||--o{ staff_shifts : schedules
    staff_shifts ||--o{ cash_drawer_sessions : opens
    cash_drawer_sessions ||--o{ cash_drawer_movements : logs
    tenants ||--o{ notifications : notifies
    tenants ||--o{ audit_logs : audits
    tenants ||--o{ outbox_events : publishes
    tenants ||--o{ idempotency_keys : deduplicates
```
