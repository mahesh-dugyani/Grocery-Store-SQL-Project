# Grocery Store Management SQL Project

This project focuses on building and analyzing a relational database for a grocery store using MySQL.  
It covers database design, ER modeling, schema creation, SQL querying, and business insights generation.

---

## 📁 Project Files

- **Grocierstore Project.sql** – Full SQL schema + all analysis queries  
- **GrociersER Diagram.mwb** – MySQL Workbench ER Diagram  
- **grocery.pptx** – Project presentation  

---

## 📘 Project Overview

A grocery store handles large volumes of data related to:

- Products  
- Categories  
- Suppliers  
- Customers  
- Employees  
- Orders & Order Details  

This project designs an optimized database structure and performs SQL-based analysis to understand business performance.

---

## 🎯 Objectives

- Design a normalized relational database for store operations  
- Create tables with primary keys, foreign keys, and constraints  
- Use SQL joins, aggregations, subqueries, and filtering  
- Extract insights related to sales, customers, suppliers, and employees  
- Generate business-level understanding using data analysis  

---

## 🗂️ Database Schema (Tables)

The project includes **7 main tables**:

- `supplier`
- `categories`
- `employees`
- `customers`
- `products`
- `orders`
- `order_details`

Each table is connected using proper **1-to-many relationships**.

---

## 🔗 ER Diagram

The ER Diagram shows:

- Supplier → Products  
- Categories → Products  
- Customers → Orders  
- Employees → Orders  
- Orders → Order Details  
- Products → Order Details  

This ensures data consistency and supports efficient querying.

---

## 📊 Key Analysis Performed

### 🧑‍🤝‍🧑 Customer Insights
- Unique customers who placed orders  
- Top customers by order count  
- Highest revenue-generating customers  

### 📦 Product Performance
- Products per category  
- Best-selling products (quantity & revenue)  
- Price variations  

### 💰 Sales & Order Trends
- Total orders  
- Monthly sales and revenue trends  
- Weekday vs weekend analysis  

### 🚚 Supplier Contribution
- Suppliers providing most products  
- Supplier-wise revenue contribution  
- Average product price per supplier  

### 👨‍💼 Employee Performance
- Employees handling the most orders  
- Employee-wise revenue  
- Average order value processed  

---

## 🧩 Challenges Faced

- Understanding complex table relationships  
- Choosing correct JOIN types  
- Maintaining data consistency with constraints  
- Working with date fields stored as VARCHAR  
- Handling aggregations across multiple tables  

---

## 🏁 Conclusion

This SQL project demonstrates how relational databases can be used to analyze retail business operations.  
By writing optimized SQL queries, we gained insights into customer behavior, product performance, order trends, supplier contribution, and employee efficiency.

The project strengthened core skills in:

- SQL querying  
- Database design  
- Data analysis  
- ER modeling  

---

## 👨‍💻 Developed By

**Mahesh Dugyani**  
Grocery Store SQL Project – 2025

---

## ⭐ Feel free to clone or download this project!
