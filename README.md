# 📊 Priya Ecommerce Sales Dashboard

An interactive **Power BI dashboard** built to analyze online sales data for an Indian ecommerce business — covering revenue, profit, customer behavior, product categories, and payment patterns across all 4 quarters.




## 📌 Project Overview

| Attribute | Details |
|---|---|
| **Tool** | Microsoft Power BI Desktop |
| **Domain** | E-Commerce / Retail Analytics |
| **Data** | 2 CSV files — Orders & Details |
| **Scope** | Pan-India sales data — 2018 |
| **Type** | Interactive BI Dashboard |

***

## 🎯 Objective

To build an interactive dashboard that helps business stakeholders:
- Monitor key sales and profit KPIs at a glance
- Identify top-performing states, customers, and product categories
- Understand payment mode preferences across customer base
- Spot profitable and loss-making periods across months and quarters

***

## 📈 Key KPIs

| Metric | Value |
|---|---|
| 💰 Total Sales Amount | ₹ 438K |
| 📦 Total Quantity Sold | 6K Units |
| 📊 Total Profit | ₹ 37K |
| 🛒 Average Order Value (AOV) | ₹ 121K |

***

## 📊 Dashboard Visuals

| Visual | Chart Type | Insight |
|---|---|---|
| Sales by State | Horizontal Bar | Maharashtra leads revenue |
| Sales by Customer | Bar Chart | Top 5 customers identified |
| Profit by Month | Clustered Bar (±) | Seasonal profit & loss trends |
| Quantity by Category | Donut Chart | Clothing 63%, Electronics 21%, Furniture 17% |
| Quantity by Payment Mode | Donut Chart | COD 44%, UPI 21%, Cards 25%, EMI 10% |
| Profit by Sub-Category | Horizontal Bar | Printers most profitable |

***

## 🧠 Key Business Insights

- 🏆 **Maharashtra** is the top revenue-generating state
- 👗 **Clothing** dominates units sold (63%), but **Printers** lead in profit
- 💳 **COD (44%)** is the most used payment mode — indicates digital payment growth opportunity
- 📉 **May, June & December** show negative profits — seasonal risk months
- 👑 **Top 5 customers** (Harivansh, Madhav, Madan Mohan, Shiva, Vishakha) contribute significantly to revenue

***

## 🗂️ Dataset Description

### Orders.csv
Contains customer and order location data.

| Column | Description |
|---|---|
| Order ID | Unique order identifier |
| Order Date | Date of order placement |
| CustomerName | Name of the customer |
| State | Delivery state |
| City | Delivery city |

### Details.csv
Contains financial and product-level transaction data.

| Column | Description |
|---|---|
| Order ID | Links to Orders.csv |
| Amount | Sale amount (₹) |
| Profit | Profit/Loss per order (₹) |
| Quantity | Units sold |
| Category | Clothing / Electronics / Furniture |
| Sub-Category | Specific product type |
| PaymentMode | COD / UPI / Card / EMI |

***

## 🛠️ Skills & Techniques Used

- ✅ Data importing and cleaning using **Power Query Editor**
- ✅ **Table joins** between two datasets using Order ID as the key
- ✅ **DAX measures** for KPI calculations (SUM, AVERAGE)
- ✅ **Dynamic filtering** using slicers (Quarter buttons + State dropdown)
- ✅ **Cross-visual filtering** — clicking any chart updates all others
- ✅ Custom chart types: Bar, Donut, Clustered Bar (positive & negative), KPI Cards

***

## 📂 Project Structure

```
Priya-Ecommerce-Sales-Dashboard/
├── README.md
├── Ecommerce_Sales_Dashboard.pbix   
├── Orders.csv
└── Details.csv
|Screenshot_dashboard
     |── dashboard-preview.png
```


## 📚 Project Learnings

1. Created interactive dashboards to track and analyze online sales data
2. Used complex parameters to drill down in worksheets with customized filters and slicers
3. Created data connections, joined tables, and built calculations to enable user-driven parameters for visualizations
4. Implemented diverse visualization types: bar charts, pie/donut charts, clustered bar charts, line charts, area charts, maps, KPI cards, and slicers

***

## 👩‍💻 Author

**Priya**


***

> ⭐ If you found this project useful or interesting, please give it a star!
