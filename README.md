# Online Retail Sales Analysis

## Project Background

### Overview

End-to-end data analysis project analyzing online retail transactions to identify revenue drivers, customer behavior, sales trends, and retention patterns.

### Business Questions

- Which products drive the most revenue?
- Who are the most valuable customers?
- How do sales trend over time?
- Are customers returning?

## Data Structure & Initial Checks

### Dataset Description

- **Source:** [Online Retail II Dataset](https://archive.ics.uci.edu/dataset/502/online+retail+ii) from the UCI Machine Learning Repository
- **Time period:** 2009–2011
- **Records after cleaning:** approximately 800,000 transactions

The dataset contains invoice numbers, product details, quantities and pricing, customer identifiers, and transaction dates. Revenue is calculated as quantity multiplied by unit price.

### Data Cleaning & Preparation

The data was cleaned using Excel Power Query:

- Removed transactions with missing customer IDs.
- Removed records with zero or negative quantity and unit price.
- Standardized dates, numbers, and text.
- Created a revenue column.
- Combined two years of data into one analysis-ready table.

The SQL analysis queries are in [`sql/analysis_queries.sql`](sql/analysis_queries.sql).

## Executive Summary

### Key Insights

- Revenue is highly concentrated among a small number of products.
- A small segment of customers contributes disproportionately to total revenue.
- Sales show strong seasonal patterns.
- Approximately 72% of customers are repeat buyers.

## Insights Deep Dive

### Key Business Questions & Analysis

#### Which products drive the most revenue?

The top three products—REGENCY CAKESTAND 3 TIER, WHITE HANGING HEART T-LIGHT HOLDER, and PAPER CRAFT LITTLE BIRDIE—generate the highest revenue. Revenue is highly concentrated, indicating that a small number of products drive a large share of total sales. Focusing promotions, pricing, and inventory optimization on these products can significantly improve overall revenue.

#### Which customer segments are most valuable?

A small group of high-value customers contributes disproportionately to total revenue. Top customers place frequent orders and have much higher lifetime value than average customers. These customers are strong candidates for VIP programs, loyalty rewards, and personalized offers.

#### How are sales trending over time?

Monthly revenue shows clear seasonality, with noticeable peaks toward the end of the year. Sales growth is not uniform across months, highlighting the importance of seasonal demand planning. Promotional campaigns and inventory planning should be aligned with high-demand periods to maximize revenue.

#### Are customers coming back? (Retention Analysis)

A repeat customer is defined as a customer with more than one order.

- **Total customers:** 5,878
- **Repeat customers:** 4,255
- **Repeat rate:** approximately 72%

The high repeat rate indicates strong customer retention, while also highlighting an opportunity to convert one-time buyers into repeat customers.

### Dashboard

An interactive Tableau dashboard visualizes the analysis. View it on [Tableau Public](https://public.tableau.com/views/OnlineRetailAnalysis_17687434834630/OnlineRetailSalesDashboard?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link).

![Online Retail Sales Dashboard](Images/Online%20Retail%20Sales%20Dashboard.png)

## Recommendations

- Focus marketing efforts on top-revenue products to maximize returns.
- Implement loyalty programs for high-value and repeat customers.
- Leverage seasonal trends to plan promotions and inventory more effectively.
- Target one-time buyers with personalized offers to improve retention.

## Assumptions & Caveats

- The raw dataset is not included due to size and licensing considerations. See [`data/raw/README.md`](data/raw/README.md) for its source and download instructions.
- The analysis covers the Online Retail II dataset from 2009–2011.
- A repeat customer is defined as a customer with more than one order.
- Revenue is calculated as quantity multiplied by unit price.

## Tools Used

- Excel (Power Query) for data cleaning and preparation
- PostgreSQL for data storage and SQL-based analysis
- Tableau for the interactive dashboard and visualization

## Project Structure

```text
Images/                              Dashboard image
data/
  raw/                               Dataset source and download instructions
  processed/                         Cleaned dataset
report/                              Detailed analysis report
sql/                                 SQL analysis queries
tableau/                             Tableau dashboard information
```

## How to Use

1. Review [`report/online_retail_sales_analysis.md`](report/online_retail_sales_analysis.md) for detailed findings.
2. Explore [`sql/analysis_queries.sql`](sql/analysis_queries.sql) for the analysis logic.
3. Interact with the [Tableau Public dashboard](https://public.tableau.com/views/OnlineRetailAnalysis_17687434834630/OnlineRetailSalesDashboard?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link).
