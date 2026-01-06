# Part 1: Code Review & Debugging

## Original Problem

The provided API endpoint creates a product and its initial inventory. While it compiles and runs, it fails under real production conditions.

---

## Issues Identified

### 1. Missing Input Validation

- Assumes all required fields exist in the request body.

### 2. SKU Uniqueness Not Enforced

- SKUs must be unique across the platform.
- Duplicate SKUs can break reporting, billing, and integrations.

### 3. Partial Database Writes

- Two separate commits are used.
- Product may be created even if inventory creation fails.

### 4. Price Precision Issue

- Price stored as float instead of decimal.
- Can cause rounding errors in financial calculations.

### 5. Products Incorrectly Tied to One Warehouse

- Products can exist in multiple warehouses.
- Inventory should be warehouse-specific, not product-specific.

### 6. No Error Handling

- Any failure results in a 500 error without meaningful feedback.

---

## Corrected Implementation

```python
from decimal import Decimal
from sqlalchemy.exc import IntegrityError

@app.route('/api/products', methods=['POST'])
def create_product():
    data = request.json

    required_fields = ['name', 'sku', 'price']
    for field in required_fields:
        if field not in data:
            return {"error": f"{field} is required"}, 400

    try:
        price = Decimal(str(data['price']))
    except:
        return {"error": "Invalid price format"}, 400

    try:
        with db.session.begin():
            product = Product(
                name=data['name'],
                sku=data['sku'],
                price=price
            )
            db.session.add(product)
            db.session.flush()

            if data.get('warehouse_id') and data.get('initial_quantity') is not None:
                inventory = Inventory(
                    product_id=product.id,
                    warehouse_id=data['warehouse_id'],
                    quantity=data['initial_quantity']
                )
                db.session.add(inventory)

        return {"message": "Product created", "product_id": product.id}, 201

    except IntegrityError:
        db.session.rollback()
        return {"error": "SKU already exists"}, 409
```
