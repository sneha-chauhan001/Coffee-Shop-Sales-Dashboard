# ☕ Coffee Shop Sales Dashboard

An interactive **Power BI dashboard** built to analyze coffee shop sales performance and identify trends across revenue, transactions, products, time, and store locations.

## 📊 Dashboard Preview

![Coffee Shop Sales Dashboard](dashboard.png)

## 🎯 Project Objective

The goal of this project is to transform coffee shop transaction data into an interactive dashboard that provides useful business insights and makes it easier to understand sales performance.

## 📌 Key KPIs

- **Total Revenue:** $698.81K
- **Total Transactions:** 149K
- **Total Items Sold:** 214K
- **Average Order Value:** $4.69

## 📈 Dashboard Analysis

The dashboard provides insights into:

- Revenue by month
- Revenue by product category
- Transactions by hour
- Transactions by day of the week
- Transactions by product category
- Top 5 products by revenue
- Revenue by store location

## 🎛️ Interactive Features

The dashboard includes slicers for:

- **Store Location**
- **Product Category**

These filters allow users to interactively explore the data and see how different selections affect the dashboard.

## 🛠️ Tools & Technologies

- **Power BI Desktop**
- **DAX**
- **Power Query**
- Data visualization
- Data analysis

## 🧮 DAX Measures

Some of the measures created for the dashboard include:

- Total Revenue
- Total Transactions
- Total Items Sold
- Average Order Value

Example:

```DAX
Total Revenue = SUM(Transactions[Revenue])
