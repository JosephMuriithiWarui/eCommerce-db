# 📦 MySQL E-commerce Database Schema

This project contains a **relational database design** for a basic **E-commerce Store**.  
It covers user management, products, suppliers, categories, inventory, orders, payments, reviews, and addresses.  

---

## 🚀 Features
- **Users & Profiles**
  - `users` for core details
  - `user_profiles` for extended info (one-to-one)
  - `roles` + `user_roles` for role-based access control (many-to-many)
- **Catalog**
  - `products`, `categories`, `suppliers`
  - `product_categories` for many-to-many relationships
  - `product_inventory` to track stock
- **Orders**
  - `orders` and `order_items` to manage purchases
  - `payments` (one-to-one with orders)
- **Addresses**
  - Multiple addresses per user, with default flag
- **Reviews**
  - `product_reviews` for user feedback
- **Indexes**
  - Optimized search on SKUs, product names, orders, and inventory

---

## 🗄️ Database Schema Overview

### Relationships
- **One-to-One**
  - `users` ↔ `user_profiles`
  - `orders` ↔ `payments`
- **One-to-Many**
  - `users` → `addresses`
  - `users` → `orders`
  - `suppliers` → `products`
  - `orders` → `order_items`
  - `products` → `product_reviews`
- **Many-to-Many**
  - `users` ↔ `roles`
  - `products` ↔ `categories`

---

## 📂 Files
- **`ecommerce_db.sql`** – Contains all `CREATE DATABASE`, `CREATE TABLE`, constraints, and indexes.

---

## ⚙️ How to Use

1. **Clone or copy the SQL file** to your machine.
2. Open MySQL Workbench or CLI and run:
   ```sql
   SOURCE ecommerce_db.sql;
or 
bash
mysql -u root -p < ecommerce_db.sql

