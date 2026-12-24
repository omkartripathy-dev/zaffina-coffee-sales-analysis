# Zaffina Coffee Sales Analysis Dashboard

An interactive **Power BI dashboard** designed to analyse sales performance, product trends, customer segments, and store performance for Zaffina, a fictional coffee shop business.

## Project Overview

The objective of this project is to transform raw sales data into meaningful business insights using Microsoft Power BI.

The dashboard provides an overview of business performance and allows users to explore revenue trends, product performance, customer distribution, and branch-level sales through interactive visualizations and slicers.

**Project Type:** Data Analytics / Business Intelligence  
**Tool:** Microsoft Power BI  
**Currency:** Indian Rupee (INR)  
**Analysis Period:** January – December 2025  
**Dataset:** Synthetic practice dataset

## Dashboard Preview

The report contains four analytical pages:

### 1. Executive Overview
- Total Revenue
- Total Orders
- Gross Profit
- Profit Margin
- Average Order Value
- Monthly Revenue Trend
- Payment Method Distribution

### 2. Sales Intelligence
- Month-over-Month Revenue Growth
- Monthly Orders by Payment Method
- Monthly sales performance analysis

### 3. Product Performance
- Revenue by Product Category
- Top 10 Products by Revenue
- Product-level performance comparison

### 4. Customer & Store Insights
- Revenue by Store
- Customer Segment Distribution
- Branch-level performance comparison

> Add your dashboard screenshots in the `IMG` folder and embed them here using their exact filenames.

## Tools & Technologies

- Microsoft Power BI
- DAX (Data Analysis Expressions)
- Power Query
- Data Modelling
- Data Cleaning and Transformation
- Data Visualization

## Dataset Structure

The project uses five related datasets:

| Dataset | Description |
|---|---|
| Orders | Order-level transaction information |
| Order_Details | Product-level order details |
| Products | Product catalogue and cost information |
| Stores | Store and branch information |
| Customers | Customer information and segments |

The dataset contains 1,000 orders and covers a fictional coffee business operating across three branches.

## Data Model

The Power BI model uses relationships between the five tables:

- Orders → Order_Details
- Products → Order_Details
- Stores → Orders
- Customers → Orders
- Date_Table → Orders

A dedicated date table was created to support time-based analysis.

## Key Business Metrics

Some of the key measures developed using DAX include:

- Total Revenue
- Total Orders
- Average Order Value (AOV)
- Gross Profit
- Profit Margin
- Total Items Sold
- Unique Customers
- Revenue per Customer
- Previous Month Revenue
- Month-over-Month Revenue Growth
- Cancellation Rate
- Discount Rate

## Interactive Features

- Date slicer
- Store selection slicer
- Synchronized filters across report pages
- Page navigation
- Interactive charts and cross-filtering

## How to Explore the Project

1. Open the `PowerBI` folder.
2. Download the `.pbix` report file.
3. Open it using Microsoft Power BI Desktop.
4. Explore the four dashboard pages.
5. Use the date and store slicers to interact with the report.

## What I Learned

Through this project, I gained practical experience in:

- Building a relational data model.
- Creating calculated measures using DAX.
- Working with date tables and time intelligence.
- Analysing business performance through KPIs.
- Designing interactive dashboards.
- Selecting appropriate visualizations for business questions.
- Presenting data in a clear and structured manner.

## Disclaimer

Zaffina is a fictional coffee shop business. All customer records, transactions, products, and store information are synthetic and were created for educational and portfolio development purposes.

This project is not based on real business transactions or audited financial data.

---

**Created by Omkar Tripathy**  
BCA Student | Aspiring Data Analyst
