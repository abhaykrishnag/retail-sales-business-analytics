# Retail Sales & Business Performance Analysis

An interactive **Power BI data analytics project** focused on analyzing retail sales, product performance, profitability, and regional business performance.

The project uses data modeling, DAX measures, and interactive visualizations to transform raw sales data into meaningful business insights.

## Project Overview

The dashboard is organized into three analytical pages:

### 1. Sales Overview
- Total Revenue
- Total Profit
- Profit Margin
- Total Orders
- Average Order Value
- Monthly Revenue Trends
- Revenue by Product Category
- Profit by Region
- Units Sold by Category
- Date-based filtering

### 2. Product Performance
- Top 10 Products by Revenue
- Revenue Contribution by Category
- Product Revenue vs Profit Analysis
- Revenue Share by Product Category
- Category-based filtering

### 3. Regional Performance
- Revenue by Region
- Profit by Region
- Actual Sales vs Sales Target
- Sales Target Achievement
- Sales Variance
- Regional Sales Summary
- Monthly Revenue Trends by Region
- Region-based filtering

## Key DAX Measures

The project uses DAX to calculate important business metrics:

| Measure | Purpose |
|---|---|
| Total Revenue | Calculates total sales revenue |
| Total Profit | Calculates total profit |
| Profit Margin % | Measures profitability as a percentage of revenue |
| Total Orders | Counts unique orders |
| Average Order Value | Calculates average revenue per order |
| Target Achievement % | Measures actual sales against targets |
| Sales Variance | Calculates the difference between actual sales and targets |

## Dataset

The project uses five datasets:

- `Orders.csv` – Sales transactions and order information
- `Customers.csv` – Customer information
- `Products.csv` – Product details and categories
- `Regions.csv` – Regional information
- `Targets.csv` – Sales targets

## Tools & Technologies

- **Power BI Desktop** – Dashboard development and visualization
- **DAX** – Business calculations and analytical measures
- **Power Query** – Data preparation and transformation
- **CSV** – Source datasets

## Repository Structure

```text
retail-sales-business-analytics/
│
├── Retail_Sales_Business_Performance_Analysis.pbix
│
├── Orders.csv
├── Customers.csv
├── Products.csv
├── Regions.csv
├── Targets.csv
│
├── screenshots/
│   ├── sales-performace.png
│   ├── product-performance.png
│   └── regional-performance.png
│
└── README.md
```

## Dashboard Preview

### 1. Sales Overview
![Sales Overview](screenshots/sale-performance.png)

### 2. Product Performance
![Product Performance](screenshots/product-performance.png)

### 3. Regional Performance
![Regional Performance](screenshots/regional-performance.png)


## How to Explore the Project

1. Clone or download this repository.
2. Install Power BI Desktop.
3. Open the `.pbix` file.
4. If prompted, update the dataset file paths.
5. Explore the dashboard using its interactive visuals and slicers.

## Project Objective

The objective of this project is to demonstrate practical skills in data analysis, business intelligence, data modeling, DAX calculations, and interactive dashboard development.

---

**Created by Abhay Krishna**  
[GitHub](https://github.com/abhaykrishnag) · [LinkedIn](https://www.linkedin.com/in/abhaykrishnag/)
