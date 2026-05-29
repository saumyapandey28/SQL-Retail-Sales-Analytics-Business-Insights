# SQL Retail Sales Analytics & Business Insights

---

## Project Overview

This project demonstrates end-to-end proficiency in SQL through 75 structured queries applied across multiple real-world datasets. It covers the complete spectrum of SQL — from database and table creation to advanced aggregations, multi-table joins, and set operations — simulating the kind of data analysis workflows used in retail, HR, and customer management domains.

---

## Datasets Used

| Dataset | Description | Key Columns |
|---|---|---|
| `online_retail_orders.csv` | 100 retail transactions across regions | order_id, customer_id, region, product_category, product_name, quantity, unit_price, total_amount, payment_method |
| `customers.csv` | Customer master data | customer_id, first_name, last_name, region, signup_date |
| `orders.csv` | Order-level records with status | order_id, customer_id, product, quantity, price, status |
| `employee.csv` | Employee HR records | emp_id, name, dept_id, salary, hire_date, job_id |
| `Employee_Join.csv` / `Department_Join.csv` | For JOIN practice across HR domain | emp_id, dept_id, dept_name, location |
| `Customer_RegionA.csv` / `Customer_RegionB.csv` | Regional customer splits | customer_id, name, region, signup_date |
| `Customers_Jan.csv` / `Customers_Feb.csv` | Monthly customer data | customer_id, name, order data |

---

## Skills & Concepts Demonstrated

### 1. Database & Table Design (Q1–Q10)
- Created databases and tables with appropriate data types and constraints
- Used `AUTO_INCREMENT` for primary keys
- Applied `ALTER TABLE` to add/drop columns dynamically
- Used `UPDATE` for batch data modification
- Used `TRUNCATE` vs `DROP` to manage table data

### 2. String & Date Operations (Q11–Q16)
- Used `CONCAT()` to merge city and country fields into readable Departure/Destination columns
- Added temporary computed columns and made them permanent via `ALTER TABLE`
- Used column aliasing (`AS`) for display-level renaming without schema changes
- Inserted and formatted date values using `CURDATE()`

### 3. Data Filtering & Retrieval (Q17–Q30)
- Used `DESCRIBE` to inspect table schema and data types
- Applied `WHERE`, `AND`, `OR`, `NOT`, `BETWEEN`, `LIKE`, `IN` across multiple filtering scenarios
- Sorted results using `ORDER BY` (ascending and descending)
- Retrieved selective columns and filtered by payment method, region, product category, and quantity thresholds

### 4. Aggregations & GROUP BY Analysis (Q31–Q45)
- Computed total revenue using `SUM(quantity * unit_price)`
- Calculated `AVG`, `MIN`, `MAX` for order values and quantities
- Counted unique customers using `COUNT(DISTINCT customer_id)`
- Grouped data by region, product category, and payment method
- Applied `HAVING` clause to filter grouped results (e.g., departments with >15 employees, avg salary >70,000)
- Identified top revenue-generating categories and highest-volume customers

### 5. JOIN Operations (Q46–Q70)
- `INNER JOIN` — Matched customers with their orders and employees with their departments
- `LEFT JOIN` — Retrieved all customers including those with no orders
- `RIGHT JOIN` — Retrieved all orders including those from unregistered customers
- `FULL OUTER JOIN` — Combined all records from both sides regardless of match
- Applied JOINs across HR domain: employee-department relationships, salary analysis per department
- Filtered JOIN results with `WHERE` conditions (e.g., city = 'Mumbai', salary > 80,000)

### 6. Set Operations (Q71–Q75)
- `UNION` — Combined RegionA and RegionB customer lists (unique records)
- `UNION ALL` — Combined both regions including duplicate records
- Filtered combined sets using `WHERE signup_date > '2023-06-01'`
- Aggregated across unioned sets to count customers per region

---

## Key Business Queries Answered

- Which region generates the highest average revenue?
- What are the top 3 product categories by total sales?
- Which payment method contributes most to revenue?
- Which customer placed the maximum number of orders?
- What is the min, max, and average order value per region?
- Which departments have an average salary above ₹70,000?
- How many employees are there per department?
- What is the total salary expenditure per department?
- Which customers from Delhi haven't placed any orders?
- How many unique customers signed up after June 2023 across both regions?

---

## Project Structure

```
SQL-Retail-Analytics/
│
├── datasets/
│   ├── online_retail_orders.csv
│   ├── customers.csv
│   ├── orders.csv
│   ├── employee.csv
│   ├── Employee_Join.csv
│   ├── Department_Join.csv
│   ├── Customer_RegionA.csv
│   ├── Customer_RegionB.csv
│   ├── Customers_Jan.csv
│   └── Customers_Feb.csv
│
├── queries/
│   └── Saumya_Pandey_SQL_Project.sql   ← All 75 queries
│
└── README.md
```

---

## Tools & Technologies

- **SQL** (MySQL / MySQL Workbench)
- **Datasets**: CSV-based relational data across retail, customer, and HR domains
- **Concepts**: DDL, DML, DQL, Aggregations, Joins, Set Operations, String Functions, Date Functions

---

## How to Run

1. Import the CSV files into your MySQL database as individual tables
2. Open `Saumya_Pandey_SQL_Project.sql` in MySQL Workbench or any SQL client
3. Execute queries sequentially (Q1 to Q75) or jump to specific sections using the question numbers

---

## Author

**Saumya Pandey** | Roll No: A039  
SQL Analytics Project — Retail, HR & Customer Domain Analysis
