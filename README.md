# Retail Sales Analysis & Business Performance Dashboard

# Project Overview

This project focuses on analyzing retail sales data to understand business performance, revenue trends, customer purchasing behavior, and product category performance.

The project follows an end-to-end data analytics workflow using Microsoft Excel, SQL, and Power BI, transforming raw retail data into meaningful business insights through data cleaning, SQL analysis, and interactive dashboard development.

# Project Objectives

- Analyze overall retail sales and revenue performance.
- Identify monthly revenue trends and changes.
- Determine top-performing product categories.
- Identify high-value customers based on spending.
- Analyze customer purchasing behavior across age groups and genders.
- Understand transaction patterns and customer segmentation.
- Present key business metrics through an interactive dashboard.

# Tools & Technologies

Tool| Purpose
Microsoft Excel| Data cleaning and preparation
SQL| Data analysis and business queries
Power BI| Interactive dashboard development

# SQL Concepts Used:

- Common Table Expressions (CTEs)
- Aggregate Functions (SUM, AVG)
- Window Functions
- LAG()
- DENSE_RANK()
- ROW_NUMBER()
- NTILE()
- CASE Statements
- PARTITION BY
- Running Totals

# Project Workflow

# 1. Data Cleaning – Microsoft Excel

- Imported and examined the raw retail sales dataset.
- Cleaned and prepared the data for analysis.
- Organized the dataset to make it suitable for SQL querying and visualization.

# 2. Data Analysis – SQL

Performed SQL-based analysis to answer important business questions:

1. Monthly Revenue Analysis: Calculated monthly revenue and compared it with the previous month to identify revenue trends.
2. Product Category Ranking: Ranked product categories based on total revenue using DENSE_RANK().
3. Top Customer Analysis: Identified customers with the highest total spending.
4. Age Group Analysis: Segmented customers into Youth, Young Adults, Adults, and Seniors to analyze revenue contribution.
5. Gender-wise Revenue Contribution: Calculated revenue contribution percentages by gender.
6. Customer Spending Analysis: Compared individual customer spending against the average customer spending.
7. Running Revenue Analysis: Calculated cumulative monthly revenue using window functions.
8. Top 3 Customers by Gender: Identified the top three spending customers within each gender using ROW_NUMBER().
9. Category-wise Monthly Trend: Analyzed monthly revenue trends for each product category using LAG().
10. Transaction Segmentation: Classified transactions into High Value and Regular segments using NTILE().

# 3. Dashboard Development – Power BI

Developed an interactive Retail Sales Performance Dashboard to monitor business performance and customer trends.

Key Performance Indicators (KPIs):

- Total Revenue
- Average Order Value (AOV)
- Total Quantity
- Total Transactions

Dashboard Visualizations:

- Monthly Revenue Trend – Line Chart
- Revenue by Product Category – Clustered Bar Chart
- Revenue Contribution by Gender – Donut Chart
- Transactions by Age Group – Column Chart

Interactive Filters (Slicers):

- Gender
- Product Category
- Date

# Key Business Analysis Areas

- Revenue performance and monthly trends.
- Product category contribution.
- Customer spending patterns.
- Gender-wise revenue distribution.
- Age-group-based purchasing behavior.
- High-value transaction segmentation.

# Project Files

- "Retail_Sales_Dashboard.pbix" – Power BI dashboard file.
- "Retail_Sales_Analysis.sql" – SQL queries used for business analysis.
- "README.md" – Project documentation.
- "Dataset/" – Raw and cleaned dataset files (if included).

# Key Learnings

- Gained practical experience in cleaning and preparing raw datasets using Excel.
- Improved SQL skills through CTEs, ranking functions, and analytical window functions.
- Learned to analyze customer behavior and retail sales performance.
- Developed interactive Power BI dashboards using KPIs, charts, and slicers.
- Strengthened end-to-end data analytics and business problem-solving skills.


# Repository Structure 

Retail-Sales-Analysis/
│
├── README.md
│
├── Dataset/
│   ├── Raw_Retail_Sales.xlsx
│   └── Cleaned_Retail_Sales.xlsx
│
├── SQL/
│   └── Retail_Sales_Analysis.sql
│
├── PowerBI/
│   └── Retail_Sales_Dashboard.pbix
│
└── Screenshots/
    └── Retail_Sales_Dashboard.png

# Author

Swathi Ponugoti

Aspiring Data Analyst | SQL | Python | Microsoft Excel | Power BI

"LinkedIn" (https://www.linkedin.com/in/swathi-ponugoti-4763ba2bb) | "GitHub" (https://github.com/Swathiponugoti13)
