# Javad-Restaurant-Sales-Analysis-SQL

SQL-based analytics project involving data quality checks, dimensional modeling using a star schema, and comprehensive restaurant sales analysis to generate meaningful business KPIs and insights.

## 📊 Project Overview

Javad Restaurant Sales Analysis (SQL) is an end-to-end data analytics project designed to analyze restaurant and food delivery sales data using structured SQL workflows and industry-standard analytical practices.

The project begins with data cleaning and validation, ensuring data accuracy and reliability by performing null checks, identifying blank values, and detecting and removing duplicate records using SQL window functions. These steps create a trusted analytical dataset and prevent misleading insights caused by poor data quality.

Once the data is cleansed, the project applies dimensional modeling using a Star Schema, a widely adopted approach in analytics and business intelligence. This design separates descriptive attributes into dimension tables and stores measurable metrics in a central fact table, improving query performance, scalability, and reporting clarity.

On top of this analytical foundation, the project delivers business KPIs and deep-dive insights across time, location, restaurants, food categories, pricing, and customer behavior. The final result is an analytics-ready dataset that can be easily consumed by BI tools such as Power BI or Tableau.

## 📁 Files

| File | Description |
|---|---|
| `Javad-Restaurant-Sales-Analysis-SQL.sql` | The full T-SQL script (SQL Server): cleaning, dimensions, fact load, KPIs |
| `README.md` | Project documentation (this file) |
| `LICENSE` | MIT License |

---

## 🗃️ Dataset & Setup

The script runs against a source table named **`[Javad's Store 1_Data]`** with these columns:

`State, City, Order_Date, Restaurant_Name, Location, Category, Dish_Name, Price_INR, Rating, Rating_Count`

The dataset itself is **not included in this repo**. To run the project, load the source data into SQL Server under that table name first, then run the script sections in order.

## 🚀 How to Run

The script is written in **T-SQL for Microsoft SQL Server** and is organized in four sections — run them in order:

1. **01_data_cleaning** — null checks, blank-value checks, duplicate detection and removal (`ROW_NUMBER()`)
2. **02_dimensions** — creates `dim_date`, `dim_location`, `dim_restaurant`, `dim_category`, `dim_dish` and the fact table `fact_javad_orders`
3. **03_fact_table** — loads the dimensions and the fact table, resolving all dimension keys
4. **04_kpi_analysis** — KPIs and deep-dive analysis queries

---

## 🎯 Business Objectives

- Ensure high-quality, analysis-ready data through systematic cleaning and validation
- Design a scalable and efficient Star Schema for analytical reporting
- Generate meaningful KPIs to evaluate restaurant sales performance
- Enable time-based, location-based, and product-level insights
- Demonstrate practical SQL skills applicable to real-world analytics roles

---

## 🧹 Data Cleaning & Validation

The raw dataset contains food delivery order records across multiple states, cities, restaurants, categories, and dishes. To ensure data integrity, the following checks are performed:

✔️ **Null Checks**

Missing values are identified in critical business columns:

- State
- City
- Order_Date
- Restaurant_Name
- Location
- Category
- Dish_Name
- Price_INR
- Rating
- Rating_Count

✔️ **Blank / Empty Value Detection**

Fields containing empty strings are detected and handled to avoid inaccurate aggregations.

✔️ **Duplicate Detection**

Duplicate records are identified by grouping across all business-critical columns (including Order_Date).

✔️ **Duplicate Removal**

SQL `ROW_NUMBER()` window functions are used to remove surplus duplicates while retaining one clean record per unique order.

---

## 🧱 Data Modeling – Star Schema

To optimize analytics and reporting performance, the project implements a Star Schema that separates dimensions from facts.

📐 **Dimension Tables**

- `dim_date` → Year, Month, Quarter, Week
- `dim_location` → State, City, Location
- `dim_restaurant` → Restaurant_Name
- `dim_category` → Cuisine / Category
- `dim_dish` → Dish_Name

⭐️ **Fact Table**

- `fact_javad_orders`
- Price_INR
- Rating
- Rating_Count
- Foreign keys to all dimension tables

Each dimension is populated with distinct values from the cleaned dataset, and the fact table is loaded with all dimensional keys properly resolved.

Grain: one row per order. Price_INR is additive (SUM); Rating is averaged (AVG), never summed; Rating_Count sums the number of ratings.

---

## 📈 Key Performance Indicators (KPIs)

🔹 **Core Metrics**

- Total Orders
- Total Revenue (INR Million)
- Average Dish Price
- Average Rating

---

## 🔍 Analytical Insights

📅 **Date-Based Analysis**

- Monthly order trends
- Quarterly order trends
- Year-over-year growth
- Day-of-week ordering patterns

🌍 **Location-Based Analysis**

- Top 10 cities by order volume
- Revenue contribution by state

🍲 **Food & Restaurant Performance**

- Top 10 restaurants by total orders
- Top-performing food categories (e.g., Indian, Chinese)
- Most ordered dishes
- Cuisine performance based on order volume and average rating

💰 **Customer Spending Behavior**

Order distribution across spending buckets:

- Under 100
- 100–199
- 200–299
- 300–399
- 400–499
- 500+

⭐️ **Ratings Analysis**

- Distribution of dish ratings from 1 to 5
- Relationship between rating counts and order volume

---

## 🛠️ Tools & Technologies

- SQL Server / T-SQL (CTEs, Joins, Window Functions, Aggregations)
- Dimensional Modeling (Star Schema)
- Analytics-Ready Data Design
- BI-Friendly Data Structures

---

## 📬 Author

Developed by **Javad Lotfi**
📧 j.lotfi2030@gmail.com
