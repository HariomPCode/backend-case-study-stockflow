# Part 2: Database Design

## Goals

- Support multiple companies and warehouses
- Allow products to exist in multiple warehouses
- Track inventory changes over time
- Support suppliers and bundled products
- Ensure scalability and data integrity

---

## Proposed Schema

### Company

- id (UUID, PK)
- name
- created_at

### Warehouse

- id (UUID, PK)
- company_id (FK)
- name
- location

### Product

- id (UUID, PK)
- company_id (FK)
- name
- sku (UNIQUE)
- price (DECIMAL)
- product_type

### Inventory

- id (UUID, PK)
- product_id (FK)
- warehouse_id (FK)
- quantity
- UNIQUE(product_id, warehouse_id)

### InventoryHistory

- id (UUID, PK)
- inventory_id (FK)
- change
- reason
- created_at

### Supplier

- id (UUID, PK)
- name
- contact_email

### ProductSupplier

- product_id (FK)
- supplier_id (FK)

### ProductBundle

- bundle_id (FK)
- child_product_id (FK)
- quantity

---

## Missing Requirements / Questions

1. Can a product have multiple suppliers?
2. Are SKUs global or company-scoped?
3. How is inventory transfer handled?
4. Do bundles reduce child inventory automatically?
5. Is inventory tracking real-time or batch-based?

---

## Design Decisions

- Inventory separated from Product for multi-warehouse support
- InventoryHistory enables auditing and analytics
- Unique constraints prevent duplicate records
- Bundle table allows nested product structures
- Indexing on SKU, product_id, warehouse_id for performance
