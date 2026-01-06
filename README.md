# Backend Case Study – StockFlow (Inventory Management System)

The case study focuses on designing and debugging a backend system for a B2B SaaS inventory management platform named **StockFlow**, used by companies to manage products, warehouses, suppliers, and inventory levels.

The solution emphasizes:

- Data consistency and transactional safety
- Scalable database design
- Real-world business logic handling
- Clear assumptions where requirements were incomplete

---

## Contents

### Part 1: Code Review & Debugging

- Identified technical and business logic issues in a product creation API
- Explained real-world production impact
- Provided a corrected, production-safe implementation

`part1_code_review.md`

---

### Part 2: Database Design

- Designed a normalized, scalable schema for multi-warehouse inventory
- Included inventory history tracking and supplier relationships
- Identified missing requirements and documented questions for stakeholders

`part2_database_design.md`

---

### Part 3: Low-Stock Alert API

- Implemented a low-stock alert endpoint
- Handled multiple warehouses, sales activity, and supplier data
- Documented assumptions, edge cases, and scalability considerations

`part3_low_stock_api.md`

---

## Assumptions

Due to intentionally incomplete requirements, assumptions were made and clearly documented in each section. In a real production setting, these would be validated with product and business teams.

---

## Tech Stack Used

- Python (Flask-style API)
- SQL / Relational Database concepts
- RESTful API design
- Transaction-based data consistency

---

## Notes

This solution prioritizes correctness, maintainability, and real-world backend constraints over quick implementations.

Prepared by: **Hariom Pandey**
