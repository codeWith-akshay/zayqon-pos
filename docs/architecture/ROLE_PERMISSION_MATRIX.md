# CafeOS — Role & Permission Matrix (RBAC)

> **Version:** 1.0 | **Status:** Draft — Awaiting Human Approval

---

## 1. System-Seeded Roles

| Role Code | Scope | Description |
|---|---|---|
| `platform_admin` | Platform (`tenant_id = NULL`) | CafeOS operator. Manages tenants, plans, billing, and platform audits. No routine access to tenant customer PII or Razorpay secrets. |
| `tenant_owner` | Tenant (all branches) | Full ownership of a restaurant business, including billing/subscription, Razorpay config, staff, roles, and reports. |
| `branch_manager` | Assigned branch(es) | Runs daily branch operations, discounts, voids, refunds (up to configured cap), POs, staff shifts, inventory adjustments. |
| `cashier` | Assigned branch(es) | Operates POS terminal, takes orders, records manual/Razorpay payments, opens/closes assigned cash drawer. |
| `waiter` | Assigned branch(es) | Views assigned tables, creates/adds to table orders, marks items served, resolves guest service requests. |
| `kitchen_staff` | Assigned branch(es) | KDS screen access only (`station=kitchen`). |
| `bar_staff` | Assigned branch(es) | BDS screen access only (`station=bar`). |
| `inventory_manager` | Assigned branch(es) / Tenant | Manages ingredients, recipes, suppliers, POs, GRNs, wastage, and stock adjustments. |
| `courier` | Assigned branch(es) | Views assigned deliveries and updates delivery status. |
| `accountant` | Tenant (read-only) | Read-only access to orders, payments, refunds, tax reports, shifts, and exports. |
| `guest_qr` | Restricted session (`table_id`) | Unauthenticated patron with valid QR token session. No access to any staff endpoint. |

Tenants may clone/create custom roles using any subset of permissions their creator already holds.

---

## 2. Permission Matrix

Legend: `✔` Allowed | `B` Branch-scoped only | `R` Read-only | `—` Denied

| Permission Group | `platform_admin` | `tenant_owner` | `branch_manager` | `cashier` | `waiter` | `kitchen` | `bar` | `inventory_mgr` | `courier` | `accountant` | `guest_qr` |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| `platform.*` | ✔ | — | — | — | — | — | — | — | — | — | — |
| `tenant.read` / `update` | R | ✔ | R | — | — | — | — | — | — | R | — |
| `subscription.read` / `manage` | R | ✔ | — | — | — | — | — | — | — | R | — |
| `branches.read` / `manage` | — | ✔ | R (B) | R (B) | R (B) | R (B) | R (B) | R (B) | R (B) | R | — |
| `staff.read` / `manage` | — | ✔ | ✔ (B) | — | — | — | — | — | — | R | — |
| `roles.read` / `assign` | — | ✔ | — | — | — | — | — | — | — | — | — |
| `settings.read` / `update` | — | ✔ | R/B | — | — | — | — | — | — | R | — |
| `payments.config` (Razorpay keys) | — | ✔ | — | — | — | — | — | — | — | — | — |
| `catalog.read` | — | ✔ | ✔ | ✔ | ✔ | R | R | R | — | R | QR menu |
| `catalog.create` / `update` / `delete` | — | ✔ | B override | — | — | — | — | — | — | — | — |
| `tax.manage` / `discounts.manage` | — | ✔ | — | — | — | — | — | — | — | — | — |
| `tables.read` / `manage` / `qr_manage` | — | ✔ | ✔ (B) | R (B) | R (B) | — | — | — | — | — | — |
| `orders.create` / `read` | — | ✔ | ✔ (B) | ✔ (B) | ✔ (B) | — | — | — | — | R | Own table |
| `orders.update` (open order) | — | ✔ | ✔ (B) | ✔ (B) | ✔ (B) | — | — | — | — | — | — |
| `orders.discount` | — | ✔ | ✔ (B) | Cap* | — | — | — | — | — | — | — |
| `orders.cancel` (void) | — | ✔ | ✔ (B) | — | — | — | — | — | — | — | — |
| `kds.read` / `update` | — | ✔ | ✔ (B) | — | — | ✔ (B) | — | — | — | — | — |
| `bds.read` / `update` | — | ✔ | ✔ (B) | — | — | — | ✔ (B) | — | — | — | — |
| `waiter.read` / `update` | — | ✔ | ✔ (B) | R (B) | ✔ (B) | — | — | — | — | — | — |
| `payments.create` / `read` | — | ✔ | ✔ (B) | ✔ (B) | — | — | — | — | — | R | Own Razorpay |
| `refunds.create` / `approve` | — | ✔ | ✔ (B) | Request | — | — | — | — | — | R | — |
| `inventory.read` / `adjust` | — | ✔ | ✔ (B) | — | — | — | — | ✔ (B) | — | R | — |
| `recipes.read` / `manage` | — | ✔ | R | — | — | R | R | ✔ | — | R | — |
| `suppliers.read` / `manage` | — | ✔ | R | — | — | — | — | ✔ | — | R | — |
| `po.create` / `approve` / `receive` | — | ✔ | ✔ (B) | — | — | — | — | ✔ (B) | — | R | — |
| `reservations.*` / `waitlist.*` | — | ✔ | ✔ (B) | ✔ (B) | R (B) | — | — | — | — | — | Create pub |
| `delivery.manage` / `update` | — | ✔ | ✔ (B) | ✔ (B) | — | — | — | — | Own (B) | — | — |
| `shifts.clock` / `cash` / `manage` | — | ✔ | ✔ (B) | Own/Cash | Own | Own | Own | Own | Own | R | — |
| `reports.read` / `export` | — | ✔ | ✔ (B) | — | — | — | — | Inv (B) | — | ✔ | — |
| `audit.read` | Platform | ✔ | R (B) | — | — | — | — | — | — | R | — |
| `files.upload` | — | ✔ | ✔ | — | — | — | — | — | — | — | — |

*\*`Cap`: Optional tenant-configured max discount percentage for cashiers (e.g., ≤ 5%), enforced server-side.*

---

## 3. Authorization Invariants

1. **Default Deny:** Missing permission decorator on a non-public route fails a startup/CI audit test.
2. **Branch Intersection:** Even if a role grants `orders.read`, the caller can only read rows where `branch_id IN request_context.allowed_branch_ids` (unless `tenant_owner` or tenant-wide grant).
3. **No Privilege Escalation:** A user assigning or modifying a role cannot include any permission code outside their own effective permission set.
4. **Separation of Duties (Optional Policy):** Refunds above a tenant-configured threshold require `refunds.approve` by a different user than `requested_by`.
5. **Immediate Revocation:** Deactivating a staff member or revoking a role deletes/invalidates Redis auth cache entries and marks `user_sessions.revoked_at`.
