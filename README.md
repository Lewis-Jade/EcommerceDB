<<<<<<< HEAD
# E‑Commerce Database Schema

This project defines a **relational database schema** for a simple e‑commerce platform using **MySQL**. It supports customers, products, categories, orders, payments, shipping, and reviews.

## Overview

The schema demonstrates good database design principles:

* **Normalization**: Tables are organized to avoid redundancy and ensure data integrity.
* **Constraints**: Primary keys, foreign keys, unique keys, and checks enforce consistency.
* **Relationships**:

  * One‑to‑Many (e.g., Customers → Orders, Products → Product Images)
  * Many‑to‑Many (e.g., Products ↔ Categories, Customers ↔ Products for wishlists)

## Key Tables

| Table                | Purpose                                                                           |
| -------------------- | --------------------------------------------------------------------------------- |
| `customers`          | Stores customer details such as name, email, and phone.                           |
| `addresses`          | One‑to‑many addresses per customer (home, work, etc.).                            |
| `categories`         | Hierarchical product categories (self‑referencing).                               |
| `products`           | Product catalog with SKU, price, and stock.                                       |
| `product_categories` | Junction table for the many‑to‑many relationship between products and categories. |
| `orders`             | Order headers with totals, status, and customer references.                       |
| `order_items`        | Line items per order, including price snapshots and quantities.                   |
| `payments`           | Payment transactions linked to orders.                                            |
| `shipments`          | Shipping details such as carrier, tracking number, and status.                    |
| `reviews`            | Customer reviews and ratings of products.                                         |
| `wishlists`          | Many‑to‑many mapping of customers to products they like.                          |

## Relationships

* **Customers → Orders**: One customer can place many orders.
* **Orders → Order Items**: Each order can contain multiple products.
* **Products ↔ Categories**: Products can belong to multiple categories.
* **Customers ↔ Products (Wishlist/Reviews)**: Customers can review or wishlist multiple products.

## Constraints and Features

* `PRIMARY KEY` on each table.
* `FOREIGN KEY` constraints with `ON DELETE`/`ON UPDATE` rules to maintain referential integrity.
* `UNIQUE` constraints for emails, SKUs, and tracking numbers.
* `CHECK` constraints (e.g., non‑negative prices and rating limits).
* Sample stored procedure `recalc_order_totals` to recompute an order’s subtotal and total.

## Setup Instructions

1. **Clone or Download** this repository.
2. Open a MySQL client and run:

   ```sql
   SOURCE ecommerce_db.sql;
   ```
3. The database `ecommerce_db` will be created with all tables and relationships.
4. (Optional) Insert sample data or create your own records to test queries.

## Example Query

List all orders with customer name and total:

```sql
SELECT o.order_id, c.first_name, c.last_name, o.total
FROM orders AS o
JOIN customers AS c ON o.customer_id = c.customer_id
ORDER BY o.order_date DESC;
```

## Notes

* Engine: **InnoDB** for transactions and foreign key support.
* Character set: **utf8mb4** for full Unicode support.
* Designed for MySQL 8.x or later. Adjust functions if using another SQL dialect.

---

This schema can serve as a foundation for an e‑commerce website or as a learning reference for database design best practices.
=======
# EcommerceDB
>>>>>>> 7749bb8ecb2c83efcbcaae41c65cc2598ae9da41
