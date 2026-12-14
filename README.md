# ☕ Cafe Sales Data Analysis Using MySQL

## 📌 Project Overview
This project focuses on analyzing cafe sales data using **MySQL**. The objective is to practice SQL queries, perform data analysis, generate meaningful business insights, and understand database optimization techniques.

The project uses a Cafe Sales dataset containing transaction-level information about products, quantities, prices, payment methods, and sales locations.

## 📂 Dataset Information

- **Dataset Name:** Cafe Sales Dataset
- **File Format:** CSV
- **Total Records:** 257
- **Total Columns:** 8

### Dataset Columns

| Column Name | Description |
|---|---|
| Transaction_ID | Unique transaction identifier |
| Item | Name of the cafe product |
| Quantity | Number of items purchased |
| Price_Per_Unit | Price per unit |
| Total_Spent | Total transaction amount |
| Payment_Method | Payment method used |
| Location | Transaction location |
| Transaction_Date | Date of transaction |

## 🛠️ Tools & Technologies
- MySQL
- MySQL Workbench
- SQL

## 📊 Tasks Performed

### 1. Basic SQL Queries
- SELECT
- WHERE
- ORDER BY
- GROUP BY

### 2. Subqueries
- Finding transactions above average spending.
- Identifying highest spending transactions.
- Filtering transactions based on average quantity.

### 3. Aggregate Functions
- SUM()
- AVG()
- COUNT()
- MAX()
- MIN()

### 4. SQL Views
- Created Sales Summary View.
- Created High Spending Transactions View.
- Retrieved data using SQL Views.

### 5. Indexing & Query Optimization
- Created indexes on Item and Payment_Method columns.
- Used EXPLAIN to examine query execution plans.
- Checked indexes using SHOW INDEXES.

## 💡 Key Learnings
- Understanding relational database concepts.
- Writing and executing SQL queries.
- Filtering and sorting datasets.
- Performing sales analysis using aggregate functions.
- Creating reusable SQL Views.
- Understanding indexing and query optimization.
- Working with MySQL Workbench.

## 🚀 How to Run This Project

1. Download or clone this repository.
2. Open MySQL Workbench.
3. Create a database named `Cafe_data`.
4. Import `Cafe_Sales.csv` into a table named `Cafe_Sales _data`.
5. Open the SQL script file.
6. Execute the queries to explore and analyze the dataset.

## 🎯 Project Objective

To strengthen practical SQL skills and develop the ability to analyze real-world business data using MySQL.

---

**Author:** Shivanshu Pathak

**Field:** MCA – Artificial Intelligence & Machine Learning

**Focus:** Data Analytics | SQL | MySQL | Business Intelligence
