# ShopSphere — Retail E-commerce Orders and Customer Analytics

**DBMS for Analytics Project · Problem 03 · Retail**  
M.Sc. Data Science (25MSDA1S04)

| | |
|---|---|
| **Student** | Supritha (26MSDSR043) |
| **Guide / Examiner** | OM Prakash |
| **Date** | 18 November 2026 |

---

## About the Project

ShopSphere is a database design and analytics project for an online retail store that
wants to know **which products, categories and customers drive revenue** — and where it
is losing money to returns.

The project builds a **relational database** for customers, products, orders, order items,
payments and returns, writes **analytical SQL** for sales trends, repeat customers and
return rates, and models the product catalogue — whose attributes differ sharply by
category — in **MongoDB** to show where a document model fits better than fixed columns.

### Dataset at a Glance

| Metric | Value |
|---|---|
| Customers | 2,500 |
| Products / Categories | 52 / 8 |
| Orders | 7,279 |
| Order lines | 13,483 |
| Payments | 6,920 |
| Returns | 668 |
| 12-month revenue | ₹26.01 Cr (Nov 2025 – Oct 2026) |

---

## Repository Contents

| File | Description |
|---|---|
| `schema.sql` | DDL — 8 tables in 3NF, constraints, keys, indexes |
| `data.sql` | Seed data loader (PostgreSQL 15, reproducible) |
| `queries.sql` | Analytical queries — revenue trends, CLV, repeat rate, return rate |
| `notebook.ipynb` | Python DB-API (psycopg2 + pandas) — data loading, analysis, charts |
| `mongo_scripts.js` | MongoDB CRUD and aggregation pipelines for the product catalogue |
| `ShopSphere_Presentation.pptx` | Full project presentation |

## Tech Stack

- **PostgreSQL 15** — relational core: transactions, triggers, analytical SQL
- **MongoDB** — flexible product catalogue with category-specific attributes
- **Python** — `psycopg2` DB-API + pandas + matplotlib for analysis and charts

---

## Schema Design (3NF)

**8 relational tables · 9 relationships · no redundancy · constraints enforced**

| Table | Primary key | Foreign keys |
|---|---|---|
| `customers` | customer_id | — |
| `addresses` | address_id | customer_id |
| `categories` | category_id | parent_id |
| `products` | product_id | category_id |
| `orders` | order_id | customer_id, ship_address_id |
| `order_items` | order_id + product_id | order_id, product_id |
| `payments` | payment_id | order_id |
| `returns` | return_id | order_id + product_id |

Key functional dependency: `order_id, product_id → quantity, unit_price, discount_pct`.
`order_items` resolves the N:M relationship between orders and products, and its
`unit_price` is kept as a **historical snapshot** so revenue analysis stays correct after
price changes.

## SQL Highlights

- **`trg_reduce_stock`** — AFTER INSERT on `order_items`; deducts quantity, raises an
  exception if stock would go negative
- **`trg_restore_stock`** — AFTER INSERT on `returns`; adds returned units back
- **`v_order_revenue`** — view that nets discounts and drops cancelled orders

## Key Findings

1. **Revenue is concentrated** — Laptops alone are 45.8% of ₹26.01 Cr, and the top 10%
   of customers generate 31% of revenue. Protect those two cohorts first.
2. **Retention beats acquisition** — 41.6% of buyers repeat (1,008 of 2,422), averaging
   2.86 orders each. Retention is the growth lever.
3. **Fashion returns are worst** — 7.2% vs 4.8% for Sports; a sizing/fit problem, not
   quality. Sizing guidance on apparel would recover roughly ₹3.2 L of refunds a year.
4. **Catalogue shape** — the ₹20k–50k price band holds the most products and highest
   stock (mid-market core); Beauty has the deepest stock at the lowest ticket size.

## How to Run

```bash
# 1. Create and load the database
psql -U postgres -c "CREATE DATABASE shopsphere;"
psql -U postgres -d shopsphere -f schema.sql
psql -U postgres -d shopsphere -f data.sql      # run with triggers DISABLED for the load

# 2. Run the analytical queries
psql -U postgres -d shopsphere -f queries.sql

# 3. Run the Python analysis
jupyter notebook notebook.ipynb

# 4. Run the MongoDB catalogue scripts
mongosh shopsphere --file mongo_scripts.js
```

> **Note:** the stock triggers were disabled during bulk loading to avoid driving
> quantities negative, then stock was recomputed from sales and returns before
> re-enabling them — a trigger is a business rule, not a bulk-load tool.
