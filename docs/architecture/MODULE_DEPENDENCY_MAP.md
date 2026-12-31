# CafeOS — Module Dependency Map

> **Version:** 1.0 | **Status:** Draft — Awaiting Human Approval

This document defines the strict Directed Acyclic Graph (DAG) of inter-module dependencies inside the FastAPI modular monolith. **No circular imports are allowed.** CI enforces this boundary using an AST import checker (`import-linter` or equivalent).

---

## 1. Layering Rules

1. **Lower tiers never import higher tiers.**
2. **Same-tier communication** uses public `service.py` interfaces or asynchronous **transactional outbox events**—never direct imports of another module's `repository.py` or `models.py`.
3. **Database integrity** uses PostgreSQL foreign keys across tables, while Python code enforces ownership (each module mutates only its own tables).
4. **`core/`** never imports from `modules/`.
5. **`audit_logs` and `outbox`** are leaf infrastructure services accessible by every module.

---

## 2. Dependency DAG Diagram

```mermaid
flowchart TB
    subgraph L0["Layer 0: Core & Leaf Services"]
        CORE["core/ (db, rls, redis, crypto, errors)"]
        AUDIT["38. audit_logs"]
        FILES["40. files"]
        LOC["39. localization"]
    end

    subgraph L1["Layer 1: Tenancy, Identity & Access"]
        TEN["2. tenants"]
        BR["3. branches"]
        ROLE["5. roles_permissions"]
        AUTH["1. auth"]
        STAFF["4. staff"]
        SET["6. settings"]
        SUB["36. subscriptions"]
    end

    subgraph L2["Layer 2: Catalog & Pricing"]
        TAX["12. tax_pricing"]
        CAT["8. categories"]
        PROD["9. products"]
        VAR["10. product_variants"]
        MOD["11. modifiers"]
    end

    subgraph L3["Layer 3: Inventory & Supply Chain"]
        INV["23. inventory"]
        LED["25. stock_ledger"]
        REC["24. recipes"]
        SUP["26. suppliers"]
        PO["27. purchase_orders"]
    end

    subgraph L4["Layer 4: Operations & Channels"]
        CUST["20. customers"]
        TAB["13. tables"]
        ORD["15. orders"]
        KDS["16. kds"]
        BDS["17. bds"]
        WAIT["18. waiter"]
        QR["19. qr_ordering"]
        POS["14. pos"]
        COUR["31. couriers"]
        DEL["30. delivery"]
        RES["28. reservations"]
        WL["29. waitlist"]
        SHIFT["33. staff_shifts"]
    end

    subgraph L5["Layer 5: Payments & Refunds"]
        PAY["21. payments"]
        REF["22. refunds"]
    end

    subgraph L6["Layer 6: Reporting, Notifications & Platform"]
        NOTIF["34. notifications"]
        DASH["7. dashboard"]
        REP["32. reports"]
        GRP["35. restaurant_groups"]
        PLAT["37. platform_admin"]
    end

    L1 --> L0
    L2 --> L1
    L3 --> L2
    L4 --> L3
    L4 --> L2
    L4 --> L1
    L5 --> L4
    L6 --> L5
    L6 --> L4
    L6 --> L3
```

---

## 3. Explicit Integration Contracts

| Caller Module | Target Module | Mechanism | Contract / Method |
|---|---|---|---|
| `orders` | `products`, `product_variants`, `modifiers` | Sync service call | `CatalogService.resolve_orderable_items(branch_id, items)` returns authoritative prices & names for snapshotting. |
| `orders` | `tax_pricing` | Sync service call | `PricingService.calculate_order_totals(line_items, discounts, tax_profile, settings)` returns integer-paise breakdown. |
| `orders` | `kds` / `bds` | Outbox event (`order.confirmed`, `order.item_updated`, `order.cancelled`) | Creates/updates `preparation_tickets` asynchronously or via in-tx handler; emits WS event. |
| `orders` | `inventory` / `stock_ledger` | Outbox event or controlled in-tx hook | `RecipeService.deduct_for_order(order_id)` posts `sale_deduction` ledger rows with row locks. |
| `payments` | `orders` | Sync service call | `OrderService.record_payment_state(order_id, paid_paise, payment_status)` after signature/capture verification. |
| `refunds` | `payments` | Sync service call | `PaymentService.execute_razorpay_refund(payment_id, amount_paise, reason)`. |
| `purchase_orders` | `stock_ledger` | Sync service call | `StockLedgerService.record_movement(type='purchase_receipt', ...)` on GRN confirmation. |
| `qr_ordering` | `auth` + `tables` | Sync service call | `TableService.verify_qr_token(raw_token)` → `AuthService.issue_guest_session(...)`. |
| `branches` | `subscriptions` | Sync service call | `SubscriptionService.assert_can_add_branch(tenant_id)`. |
| `staff` | `subscriptions` | Sync service call | `SubscriptionService.assert_can_add_staff(tenant_id)`. |
| `pos` | `staff_shifts` | Sync service call | `ShiftService.record_cash_sale(branch_id, register_id, amount_paise)`. |
| `platform_admin` | `tenants`, `subscriptions` | Sync service call | Explicit platform-scope methods requiring `scope='platform'`. |
| All modules | `audit_logs` | Sync in-tx call | `AuditService.log(action, resource, before, after)` — commits atomically with business change. |
| All modules | `core.outbox` | Sync in-tx call | `OutboxWriter.emit(event_type, aggregate, payload)` — commits atomically with business change. |

---

## 4. Forbidden Dependencies (Enforced Rules)

| Forbidden Edge | Reason | Approved Alternative |
|---|---|---|
| `payments` (tenant) ↔ `subscriptions` (platform) | Prevents credential or ledger cross-contamination between tenant Razorpay and platform Razorpay. | Completely separate services, DB tables, webhook endpoints, and secret keys. |
| `orders` → `pos` / `qr_ordering` / `waiter` | Channel modules depend on `orders`, never the reverse. | `orders` emits domain events via outbox. |
| `inventory` → `orders` | Keeps inventory reusable and acyclic. | `orders` triggers `recipes`/`stock_ledger` using `reference_type='order'`. |
| Any module → another module's `repository.py` | Breaks encapsulation & tenant-boundary review. | Call public `service.py` contract only. |
| `reports` / `dashboard` mutating operational tables | Analytics must remain side-effect free. | Read-only SQL / materialized rollups owned by `reports`. |
