# Part 3: Low-Stock Alerts API

## Endpoint

GET /api/companies/{company_id}/alerts/low-stock

---

## Business Rules

- Threshold varies by product type
- Only products with recent sales activity are considered
- Multiple warehouses per company supported
- Supplier details included for reordering

---

## Assumptions

- Sales data is stored in a `sales` table
- Recent sales = activity within last 30 days
- Days until stockout = current_stock / avg_daily_sales
- One primary supplier per product

---

## Implementation (Simplified)

```python
@app.route('/api/companies/<company_id>/alerts/low-stock', methods=['GET'])
def low_stock_alerts(company_id):
    alerts = []

    products = Product.query.filter_by(company_id=company_id).all()

    for product in products:
        threshold = get_threshold(product.product_type)

        inventories = Inventory.query.join(Warehouse).filter(
            Warehouse.company_id == company_id,
            Inventory.product_id == product.id
        ).all()

        for inv in inventories:
            if inv.quantity >= threshold:
                continue

            avg_daily_sales = get_avg_daily_sales(product.id)
            if avg_daily_sales == 0:
                continue

            supplier = get_primary_supplier(product.id)

            alerts.append({
                "product_id": product.id,
                "product_name": product.name,
                "sku": product.sku,
                "warehouse_id": inv.warehouse_id,
                "warehouse_name": inv.warehouse.name,
                "current_stock": inv.quantity,
                "threshold": threshold,
                "days_until_stockout": inv.quantity // avg_daily_sales,
                "supplier": supplier
            })

    return {
        "alerts": alerts,
        "total_alerts": len(alerts)
    }
```
