# 📦 Supply Chain Analytics Dashboard

### End-to-End Data Analytics Project | Python • SQL • Power BI

---

## 📌 Project Overview

This project presents a complete **Supply Chain Analytics workflow** starting from raw data processing to interactive dashboard reporting.

The analysis was designed to identify:

* Revenue opportunities
* Customer contribution
* Product performance
* Delivery bottlenecks
* Shipping inefficiencies
* Business improvement opportunities

The complete workflow includes:

Data Cleaning → Feature Engineering → Exploratory Data Analysis → SQL Analysis → Dashboard Development → Business Insights

---

## 🎯 Business Objective

The objective of this project was to answer key business questions:

* Which regions generate the highest sales and profit?
* Which products contribute most to revenue?
* Which shipping methods experience maximum delays?
* How do delays affect business performance?
* Which customer segments contribute maximum value?
* How can supply chain efficiency be improved?

---

# 🛠 Tools & Technologies

| Tool             | Purpose           |
| ---------------- | ----------------- |
| Python           | Data Cleaning     |
| Pandas           | Data Processing   |
| Jupyter Notebook | Data Analysis     |
| PostgreSQL       | Database          |
| SQL              | Business Analysis |
| Power BI         | Dashboard         |
| DAX              | KPI Calculations  |
| GitHub           | Documentation     |

---

# 🧹 Data Cleaning & Feature Engineering

Data preprocessing was performed in Jupyter Notebook.

### Cleaning Steps

✔ Removed unnecessary columns
✔ Handled missing values
✔ Converted date columns
✔ Standardized values
✔ Created new business features

### Features Created

| Feature               | Description                          |
| --------------------- | ------------------------------------ |
| Delay Days            | Actual Shipping − Scheduled Shipping |
| Is Delayed            | Delivery Delay Flag                  |
| Order Processing Time | Shipping Time                        |
| Order Month           | Month Extraction                     |

---

# 📊 Dashboard Overview

## Executive Dashboard

### KPIs

| Metric            | Value  |
| ----------------- | ------ |
| Total Sales       | 35.21M |
| Total Orders      | 173K   |
| Total Profit      | 3.81M  |
| Avg Order Value   | 203.83 |
| Avg Shipping Days | 3.50   |
| Delayed Orders    | 54.7%  |

### Insights

* Revenue is concentrated across selected regions.
* Top categories contribute majority of sales.
* Monthly sales fluctuate over time.
* Delayed deliveries remain a business challenge.

---

## Shipping & Operations Dashboard

### KPIs

| Metric         | Value     |
| -------------- | --------- |
| Delayed Orders | 54.7%     |
| On-Time Orders | 45.29%    |
| Average Delay  | 0.57 Days |

### Insights

* Standard shipping experiences higher delivery time.
* Regional differences affect operational efficiency.
* Delay percentage changes throughout the year.
* Delivery performance directly impacts operations.

---

## Product & Customer Dashboard

### KPIs

| Metric        | Value |
| ------------- | ----- |
| Customers     | 20K   |
| Product Sales | 2K+   |

### Insights

* Revenue depends heavily on top products.
* Consumer segment contributes strongest profit.
* Geographic sales concentration exists.

---

# 🧠 SQL Analysis

Business questions solved:

### Revenue Analysis

* Top performing regions
* Product revenue contribution
* Monthly sales trends

### Operations Analysis

* Shipping delay percentage
* Delivery efficiency
* Delay severity

### Customer Analysis

* Customer profitability
* Customer contribution

### Advanced SQL Concepts Used

* CTE
* Window Functions
* Aggregation
* Ranking
* CASE WHEN
* LAG()

---

# 📌 Key Business Insights

### 1. Delivery performance is the largest operational challenge.

Over half of orders experienced delays.

### 2. Revenue concentration exists.

Small groups of regions and products drive most business value.

### 3. Customer profitability varies.

Customer segments contribute differently to overall profit.

### 4. Operational efficiency affects financial outcomes.

Improving delivery can improve customer experience and profitability.

---

# 🚀 Recommendations

### Operations

Improve logistics monitoring and delay tracking.

### Shipping

Optimize slow shipping methods.

### Revenue

Increase investment in top-performing categories.

### Customer

Focus retention strategies on profitable customers.

### Forecasting

Use monthly trends for inventory planning.

---

# 📷 Dashboard Screenshots

Add images inside repository and use:

```md
![Executive Dashboard](screenshots/executive.png)

![Shipping Dashboard](screenshots/shipping.png)

![Product Dashboard](screenshots/product.png)
```

---

# 📂 Project Files

```text
Supply Chain Analytics
│
├── supply_chain_analysis.ipynb
├── analysis_queries.sql
├── Supply_Chain_Report.pbix
├── README.md
└── screenshots/
```

---

# 👩‍💻 Author

Prachi Singh

Data Analytics | SQL | Python | Power BI

---

⭐ If you liked this project, consider giving it a star.
