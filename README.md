# Olist Brazilian E-Commerce Product Analytics

## Project Overview

An end-to-end product analytics project using the Olist Brazilian E-Commerce dataset. The project explores sales performance, customer purchasing behaviour, customer reviews, and delivery performance to identify meaningful business insights.

The goal is to understand business performance and use data to support better decision-making.

## Tools & Technologies

- **Programming:** Python
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn
- **Environment:** Jupyter Notebook, VS Code
- **Database:** PostgreSQL (planned)

## Dataset

The project uses nine related datasets from the Olist Brazilian E-Commerce dataset:

- Customers
- Orders
- Order Items
- Products
- Payments
- Reviews
- Sellers
- Geolocation
- Category Translation

The datasets contain information about approximately 100,000 orders and related e-commerce transactions.

## Project Structure

```text
olist-product-analytics/
│
├── dataset/                  # Original datasets
│
├── cleaned_data/             # Cleaned datasets
│
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   ├── 02_data_cleaning.ipynb
│   └── 03_exploratory_data_analysis.ipynb
│
└── README.md
```

## Project Progress

### 1. Data Understanding — Completed
- Explored all nine datasets.
- Examined dataset dimensions, columns and data types.
- Identified data quality issues.

### 2. Data Cleaning — Completed
- Cleaned and validated all nine datasets.
- Handled missing values and data inconsistencies.
- Saved cleaned datasets for further analysis.

### 3. Exploratory Data Analysis — In Progress

**Product & Revenue Analysis**
- Analysed order status and monthly revenue.
- Identified top-selling products and product categories.
- Compared category revenue and average selling prices.

**Customer Behaviour Analysis**
- Analysed repeat and one-time customers.
- Calculated customer purchasing frequency.
- Performed RFM (Recency, Frequency, Monetary) analysis.
- Segmented customers based on purchasing behaviour.
- Compared revenue contribution across customer segments.

**Review Analysis**
- Examined review score distribution.
- Analysed reviews across product categories.
- Investigated the relationship between delivery performance and customer satisfaction.

**Delivery Analysis**
- Calculated actual delivery time.
- Compared actual and estimated delivery dates.
- Analysed early and late delivery performance.

## Key Business Findings

| Metric | Result |
|---|---:|
| Total Product Revenue | R$13.59 Million |
| Total Orders | 99,441 |
| Delivered Orders | 96,478 |
| Average Order Value | R$136.68 |
| Repeat Purchase Rate | 3.12% |
| Overall Average Review Score | 4.09 / 5 |
| Early Delivery Rate (valid delivered orders) | 91.89% |

### Customer Segmentation
- Recent Customers and Big Spenders together contributed 73.45% of analysed customer-segment revenue.
- RFM analysis identified different customer groups based on purchasing behaviour.

### Customer Satisfaction
- Late deliveries received an average review score of 2.57.
- On-time or early deliveries received an average review score of 4.29.

## Future Work

- Complete delivery performance analysis.
- Conduct seller performance analysis.
- Perform SQL-based business analysis.
- Build an interactive Power BI dashboard.
- Develop actionable business recommendations.

## Project Status

**Ongoing** — Data understanding and cleaning are complete. Exploratory analysis is in progress, with SQL analysis and Power BI dashboard development planned for subsequent stages.


note:
unable to put datasets due to size 
