# Retail Waste & Demand Analytics

## 📌 Project Overview

Retail businesses need to balance sales demand, inventory availability, spoilage, stockouts, delivery operations, and changing environmental conditions.

This project analyzes retail operational data to identify revenue performance, demand patterns, inventory inefficiencies, spoilage and wastage, stockout risk, potential revenue opportunities, delivery conditions, and weather-related operational risks.

The project follows an end-to-end analytics workflow using Python for data analysis and Power BI for interactive business intelligence reporting.

---

## 🎯 Business Objectives

- Analyze revenue performance across states and cities.
- Identify high-performing and underperforming locations.
- Analyze demand patterns across products and cities.
- Identify demand and inventory imbalances.
- Identify overstocked products.
- Identify products and stores with high spoilage/wastage.
- Analyze stockout risk and estimated revenue opportunity lost due to insufficient inventory.
- Identify the highest-revenue product category.
- Analyze the relationship between weather conditions and operational planning.
- Build an interactive Power BI dashboard for business decision-making.

---

## ❓ Business Questions

1. Which states and cities are driving the highest revenue, and which locations are underperforming?

2. Which store–product combinations are generating high sales but also creating significant inventory waste or spoilage risk?

3. Which stores and products have the highest stockout risk, and what is the estimated revenue opportunity lost due to insufficient inventory?

4. Which product category generates the highest revenue?

5. Which products are overstocked products?

6. Which products have the highest spoilage/wastage?

7. Which stores have the highest spoilage/wastage?

8. Which product has the highest demand in each city?

9. How can weather patterns be used to optimize inventory, delivery planning, and product availability across locations?

---

## 🛠️ Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Power BI
- DAX
- CSV / Excel-compatible data files

> SQL was not used in this project.

---

## 📂 Datasets

The project uses multiple datasets covering different parts of the retail operation:

| Dataset | Description |
|---|---|
| `orders.csv` | Order-level transaction data |
| `order_items.csv` | Product-level order information |
| `products.csv` | Product and category information |
| `stores.csv` | Store, city, and state information |
| `inventory_weekly.csv` | Inventory, demand and spoilage-related information |
| `deliveries.csv` | Delivery and operational information |
| `weather_daily.csv` | Daily weather and temperature information |

---

## 🔄 Project Workflow

```text
Raw CSV Data
     ↓
Data Loading
     ↓
Data Understanding
     ↓
Data Cleaning & Validation
     ↓
Exploratory Data Analysis (EDA)
     ↓
Business Question Analysis
     ↓
Python Visualizations
     ↓
Power BI Data Modeling
     ↓
DAX Measures
     ↓
Interactive Power BI Dashboard
     ↓
Business Insights & Recommendations
