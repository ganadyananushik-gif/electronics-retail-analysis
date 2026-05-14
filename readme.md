# Global Electronics Retailer: Sales & Customer Analysis

A comprehensive data analysis project focused on understanding sales performance, customer demographics, and operational efficiency for a global electronics retailer (2016–2021).

##  Project Overview

The goal of this project is to transform raw retail data into actionable business insights. The analysis covers financial health, geographic distribution, product popularity (Pareto principle), YoY growth dynamics, and deep customer behavioral patterns — particularly within the **"Silver Economy"** (65+ age segment).

## Tech Stack

**Core Technologies:**
<br>
![Python](https://img.shields.io/badge/Python-3.10-blue)
![Pandas](https://img.shields.io/badge/Pandas-2.0-lightgrey)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.7-orange)
![Seaborn](https://img.shields.io/badge/Seaborn-0.12-teal)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)

##  Key Insights

- **Financials:** Gross Margin held stable at **58–59%** across all years and geographies — a sign of strong pricing discipline.
- **Growth Peak:** Revenue peaked at **$18.3M in 2019** (+43% YoY), with the sharpest acceleration in 2018 (+72% YoY).
- **Top Channel:** The Online store outperformed every physical retail location in total revenue.
- **Customer Core:** The **65+ age segment** is the primary revenue driver, favoring Desktops, TVs, and Laptops.
- **Inventory:** 37.5% of subcategories generate **80% of total revenue** (Pareto principle).

## Dataset

**Source:** Global Electronics Retailer (2016–2021)

The analysis is based on five interconnected tables:

| File | Description |
| :--- | :--- |
| **Customers.csv** | Demographics: location, gender, birthday. |
| **Products.csv** | Product details, categories, and costs in USD. |
| **Sales.csv** | Transactions: order dates, quantities, and store keys. |
| **Stores.csv** | Physical location details and square footage. |
| **Exchange_Rates.csv** | Currency conversion for global financial accuracy. |

##  Analysis Steps

1. **Data Cleaning & Preprocessing** — handled missing values, formatted dates and currency strings
2. **Feature Engineering** — calculated Revenue, Total Cost, Profit, Customer Age at time of order
3. **EDA:**
   - Time-series and YoY growth analysis of revenue by category
   - Geographic sales distribution (USA vs. Global)
   - Pareto analysis for product subcategories
4. **Store Performance** — revenue and efficiency metrics by store
5. **Customer Segmentation** — behavioral analysis by gender and age groups
6. **Logistics Audit** — delivery lead times across cities and countries

##  Visualizations

- Revenue Dynamics by Category (yearly bar charts)
- YoY Revenue Growth (% bar chart with positive/negative coloring)
- Sales Heatmap for the 65+ segment by country
- Demand Structure by Country (stacked bar charts)


##  Business Recommendations

- **Target the 65+ segment** with messaging focused on reliability and premium quality
- **Scale the Online channel** — leverage its success to penetrate European markets further
- **Address delivery delays** in smaller US and UK cities (up to 17 days) to protect premium brand experience

##  How to Run

1. Clone this repository:
```bash
   git clone https://github.com/ganadyananushik-gif/electronics-retail-analysis.git
   ```
   
2. Download the dataset from [Maven Analytics](https://mavenanalytics.io/data-playground/global-electronics-retailer) and place the CSV files in:
data/Global+Electronics+Retailer/
3. Install dependencies:
```bash
   pip install pandas matplotlib seaborn jupyter
```
4. Launch the notebook:
```bash
   jupyter notebook electronics-retail-analysis.ipynb
```

##  Author

**Anush Ganadyan** ·[GitHub](https://github.com/ganadyananushik-gif)· [LinkedIn](https://www.linkedin.com/in/anush-ganadyan-47a955326/)


```python

```
