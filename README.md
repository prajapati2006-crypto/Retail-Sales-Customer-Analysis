# Retail-Sales-Customer-Analysis
 Retail sales and customer behaviour analysis using Python, Pandas, NumPy, Matplotlib and Seaborn.

# Retail Sales & Customer Analysis Using Python

## Project Overview
This project focuses on analysing retail sales data and customer purchasing behaviour using Python. The objective is to identify sales trends, understand customer segments, evaluate product category performance and generate actionable business insights.

The project uses a synthetic dataset containing 1,000 retail transactions from 2025.

## Business Objectives
- Analyse overall retail sales performance.
- Identify high-revenue product categories.
- Understand monthly sales trends.
- Analyse customer purchasing behaviour.
- Evaluate payment method preferences.
- Identify customer age group patterns.
- Generate data-driven business recommendations.

## Tools & Technologies
- **Python** – Data analysis
- **Pandas** – Data manipulation and cleaning
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **Google Colab** – Development environment

## Dataset Description

The dataset contains 1,000 transactions and 10 original columns.

| Column | Description |
|---|---|
| transaction_id | Unique transaction identifier |
| date | Transaction date |
| customer_id | Customer identifier |
| gender | Customer gender |
| age | Customer age |
| product_category | Product category |
| quantity | Number of units purchased |
| price_per_unit | Price of one unit |
| total_amount | Total transaction amount |
| payment_method | Payment method used |

## Project Workflow

### 1. Data Loading
- Imported the dataset using Pandas.
- Examined the dataset structure and dimensions.
- Reviewed column names and data types.

### 2. Data Cleaning
- Checked for duplicate records.
- Identified missing values.
- Replaced missing age values using the median.
- Replaced missing gender and payment method values with "Unknown".
- Converted the date column into datetime format.

### 3. Exploratory Data Analysis (EDA)
Performed analysis across the following areas:

- Overall sales performance
- Product category revenue
- Monthly sales trends
- Top 10 customers by revenue
- Gender distribution of transactions
- Payment method preferences
- Customer age group analysis
- Product quantity analysis
- Correlation analysis

### 4. Key Performance Indicators (KPIs)
- Total Revenue
- Total Transactions
- Total Customers
- Average Transaction Value
- Total Units Sold

### 5. Data Visualization
Created visualizations using Matplotlib and Seaborn, including:
- Bar charts
- Line charts
- Pie charts
- Correlation heatmaps

## Business Insights

The analysis is designed to identify:
- Best-performing and low-performing product categories.
- Monthly sales fluctuations.
- High-value customers.
- Popular payment methods.
- Revenue contribution by customer age group.
- Categories with the highest sales volume.

## Business Recommendations

Based on the analysis, retail businesses can investigate opportunities to:
- Improve marketing strategies for product categories.
- Plan promotional campaigns during weaker sales periods.
- Develop targeted customer engagement strategies.
- Improve payment convenience.
- Make better inventory planning decisions.

## Project Files

| File | Description |
|---|---|
| Retail_Sales_Customer_Analysis.ipynb | Python analysis notebook |
| retail_sales_dataset.csv | Original dataset |
| retail_sales_cleaned.csv | Cleaned dataset |
| README.md | Project documentation |

## Conclusion

This project demonstrates the application of Python for retail data analysis, data cleaning, exploratory data analysis and business decision-making. It highlights how data analytics can help businesses understand sales performance and customer behaviour.

**Note:** The dataset is synthetic and created for educational and portfolio purposes. Revenue is analysed using transaction amounts; profit is not calculated because product cost data is unavailable.
