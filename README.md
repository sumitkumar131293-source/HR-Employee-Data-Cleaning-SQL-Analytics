# HR & Employee Data Cleaning and Workforce Analytics (PostgreSQL)

## 📌 Project Overview
This end-to-end SQL project demonstrates raw HR data ingestion, auditing, deduplication, standardization, and cross-table workforce analytics using **PostgreSQL**.

## 🗂️ Database Schema (`hr_analytics_db`)
* **`raw_departments`**: Department details, locations, and annual budgets.
* **`raw_employees`**: Employee profiles, job titles, contact info, reporting hierarchy, and hire dates.
* **`raw_salaries`**: Base salary, bonus, total compensation, and sales generated.

## 🛠️ Key SQL Techniques Used
* **Data Cleaning & Deduplication**: `ctid` self-joins, `ROW_NUMBER()` CTEs, `IS NOT DISTINCT FROM`, and safe ACID transactions (`BEGIN` / `COMMIT`).
* **Data Standardization**: `COALESCE()`, `TRIM()`, `REPLACE()`, and permanent `UPDATE` operations.
* **Advanced Analytics**: Window functions (`DENSE_RANK()`, `LAG()`, cumulative `SUM() OVER`), `LEFT` & `INNER` multi-table `JOIN`s, `GROUP BY` / `HAVING`, and `CASE` tier segmentation.

## 📊 Key Business Insights
* **Budget Utilization**: Total annual budget across 5 departments is **11,700,000**, led by Engineering (5,000,000) and Sales (3,500,000).
* **Revenue Leaders**: Sales (**730,000**) and Engineering (**280,000**) drove post-2021 sales, with Rohan Mehta and Sneha Kapoor classified as **Star** performers.
