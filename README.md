<div align="center">

# 🛒 E-Commerce Sales & Customer Analytics

### An interactive two-page Tableau dashboard covering 5 years of sales (2021–2025)

![Tableau](https://img.shields.io/badge/Tableau-2026.2-E97627?style=for-the-badge&logo=tableau&logoColor=white)
![Data](https://img.shields.io/badge/Data-CSV-217346?style=for-the-badge)
![Orders](https://img.shields.io/badge/Orders-138K-3B82F6?style=for-the-badge)
![Pages](https://img.shields.io/badge/Dashboard-2_Pages-8B5CF6?style=for-the-badge)

[📊 Preview](#-dashboard-preview) • [💡 Insights](#-key-insights) • [🗂️ Data](#️-dataset) • [🚀 Run it](#-getting-started)

</div>

---

## 🎯 Objective

Turn raw order, item and product data into a clear view of **sales performance**, **product demand** and **customer behaviour**.

## 📌 Headline Numbers

<div align="center">

| 💰 Revenue | 📈 Profit | 🧾 Orders | 🛍️ Avg. Order Value |
|:---:|:---:|:---:|:---:|
| **$177.13M** | **$76.15M** | **138.12K** | **$1.28K** |

| 👥 Customers | 🔁 Repeat Customers | ⭐ Avg. Rating | 📦 Units Sold |
|:---:|:---:|:---:|:---:|
| **24.91K** | **24.39K** | **3.68** | **775.56K** |

</div>

> ℹ️ Figures include all order statuses (Completed, Pending, Cancelled and Returned).

## 📊 Dashboard Preview

### Page 1 · Sales Overview
![Sales Overview](Dashboard/Page%201.png)

### Page 2 · Customers & Products
![Customers and Products](Dashboard/Page%202.png)

## 🧩 What's Inside

| 📄 Page 1: Sales | 📄 Page 2: Customers & Products |
|---|---|
| Monthly sales and profit trend | Customer segment analysis |
| Payment method split | Customer distribution by region |
| Top 10 products by revenue | Top 10 products by units sold |
| Sales by region | Product category performance |

🎛️ **Filters:** Order Status · Sales Channel · Product Category · Region · Year

## 💡 Key Insights

- 🌍 **South leads all regions** with $55.59M, about 31% of revenue.
- 🎄 **Year-end is the peak:** November and December bring in about 25% of revenue.
- 💳 **Cards dominate:** Credit (30.14%) and Debit (19.96%) together make up half of the payment split.
- 👤 **Consumer is the largest segment**, followed by Premium.
- 🔁 **Repeat buying is very high:** about 98% of customers ordered more than once.

## 🗂️ Dataset

| File | Rows | Description |
|---|---:|---|
| `ecommerce_sales_customer_analytics_150k.csv` | 138,116 | Orders, customers, payments, delivery and reviews |
| `order_items.csv` | 397,569 | Line items within each order |
| `product_catalog.csv` | 1,175 | Product, category, brand and supplier details |

### 🔗 Data Model

```mermaid
erDiagram
    ORDERS ||--o{ ORDER_ITEMS : "order_id"
    PRODUCT_CATALOG ||--o{ ORDER_ITEMS : "product_id"
```

## 🧮 Calculated Fields

| Metric | Logic |
|---|---|
| Total Revenue | `SUM([net_sales])` |
| Total Profit | `SUM([profit])` |
| Total Orders | `COUNTD([order_id])` |
| Average Order Value | `SUM([net_sales]) / COUNTD([order_id])` |
| Repeat Customer Flag | `{ FIXED [customer_id] : COUNTD([order_id]) } > 1` |

## 📁 Project Structure

```text
Project/
├── 📂 Dashboard/
│   ├── 🖼️ Page 1.png
│   └── 🖼️ Page 2.png
├── 📂 Dataset/
│   ├── 📄 ecommerce_sales_customer_analytics_150k.csv
│   ├── 📄 order_items.csv
│   └── 📄 product_catalog.csv
├── 📊 Project.twb
└── 📝 README.md
```

## 🚀 Getting Started

1. Download or clone this repository.
2. Open `Project.twb` in **Tableau Desktop 2026.2** or later.
3. If Tableau asks for the data source, point it to the files in `Dataset/`.
4. Use the filters and page buttons to explore.

---

<div align="center">

**Made by Arfan Pedekar** · [GitHub](https://github.com/Arfanpedekar)

⭐ If you found this project useful, consider giving it a star!

</div>
"# ecommerce-sales-customer-analytics" 
