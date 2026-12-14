# Retail Sales & Business Performance Analytics

[![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Curation-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Tableau](https://img.shields.io/badge/Tableau-Interactive%20Dashboard-E97627?logo=tableau&logoColor=white)](https://public.tableau.com/views/AnalysisMultipleCountriesRetailData/AnalysisRetail?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## 📌 Project Overview

This project delivers an end-to-end **Data Curation, Exploratory Data Analysis (EDA), and Business Intelligence** workflow using **Python** and **Tableau** on an international retail dataset spanning five countries (`March 2023 – February 2024`).

Covering **302,010 orders**, **86,765 customers**, **772,266 units sold**, and **315 unique products** generating **$87.13M in total revenue**, the analysis uncovers key drivers of profitability, product volume-to-margin trade-offs, operational bottlenecks, customer RFM segments, and monthly cohort retention.

🔗 **[Explore the Live Interactive Tableau Dashboard](https://public.tableau.com/views/AnalysisMultipleCountriesRetailData/AnalysisRetail?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)**

---

## 🎯 Project Objectives

- **Data Curation & Enrichment:** Clean, deduplicate, standardize, and engineer key business metrics (COGS, Gross Profit, Profit Margins, RFM Segments, and Acquisition Cohorts).
- **Financial & Profitability Analysis:** Evaluate revenue, Cost of Goods Sold (COGS), gross profit, and margin performance across product hierarchies.
- **Temporal & MoM Trend Analysis:** Track seasonal, quarterly, monthly, daily, hourly, and Month-over-Month (MoM) sales performance.
- **Geographic Benchmarking:** Compare retail activity across the **USA, Canada, UK, Germany, and Australia** down to the state and city levels.
- **Product Demand & Margin Strategy:** Contrast high-volume categories against high-margin product lines.
- **Operational & Order Fulfillment:** Assess shipping speed preferences, order delivery rates, payment methods, and customer rating distributions.
- **Customer & Cohort Retention:** Segment customers via RFM modeling and track long-term monthly retention rates.

---

## 📊 Key Analytical Highlights

| Metric / Dimension | Key Finding |
| :--- | :--- |
| **Total Revenue & Profit** | **$87,131,866** Revenue \| **$66,387,080** COGS \| **$20,744,787** Gross Profit (**24%** Margin) |
| **Order & Pricing Benchmarks** | **302,010** Orders \| **$288.51** Average Order Value (AOV) \| **$273.60** Average Price \| **3** Avg. Units/Order |
| **Category Revenue vs. Profit** | **Electronics** leads revenue (**$44.58M**) at a **16%** margin, while **Home Decor** leads gross profit (**$9.46M**) at a **28%** margin |
| **Volume vs. Margin Leaders** | **Grocery** leads unit sales (**426,925** units, led by *Water* at `200,917` units), whereas **Clothing** achieves the highest margin (**50%**) |
| **Temporal Peaks** | Peak sales occur in **August** (**$7.51M**), **Spring** (**$22.05M**), **Q3** (**$22.04M**), and on **Thursdays** (**$12.66M**) |
| **Operational Metrics** | **43%** Delivered Order Rate (`130,502` orders); **35%** Low Rating Rate (1–2 stars); **Same-Day** (`104,250`) is the top shipping choice |
| **Customer & RFM Insights** | **86,765** Customers \| **$1,004** Avg. Customer Value \| **25%** Repeat Rate; **Loyal** (`$33.61M`) & **Champions** (`$30.23M`) drive 73%+ of revenue |
| **Cohort Retention** | Monthly acquisition cohorts maintain a consistent **~23%–25%** post-Month-1 retention rate across subsequent months |

---

## 📈 Tableau Dashboard Architecture

The interactive Tableau workbook (**Retail Sales And Business Performance Analytics**) is organized into **8 dedicated analytical views**:

1. **Financial Performance:** Executive KPIs (Revenue, COGS, Gross Profit, Margin %, AOV) alongside Category, Type, and SKU-level revenue and profit rankings.
2. **Revenue:** Multi-granularity temporal breakdowns (Season, Quarter, Month, Day of Week, Hour of Day) and revenue by RFM segment.
3. **MoM Analysis:** Month-over-Month percentage growth and trend tracking for both order quantity and total revenue.
4. **Country Performance:** Interactive geospatial map visualizing city- and region-level retail distribution across all five countries.
5. **Product:** Demand vs. profitability analysis comparing total units sold against Gross Profit Margin % across categories and products.
6. **Orders:** Operational breakdown by Order Status, Shipping Method, Payment Method, Customer Ratings, and Delivered Order Rate %.
7. **Customer:** Demographic splits, RFM segment distribution, purchase frequency, and Top 10 vs. Bottom 10 customers by spend.
8. **Cohort Analysis:** Acquisition cohort heatmaps tracking active returning customers and Month Retention Rate % from March 2023 to February 2024.

---

## 🛠️ Tools & Technologies

- **Language:** Python 3.x
- **Data Manipulation & Analysis:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn, Colorcet, Tableau Public
- **Environment:** Jupyter Notebook

---

## 📂 Dataset Information

- **Source:** [Retail Analysis Large Dataset – Kaggle](https://www.kaggle.com/datasets/sahilprajapati143/retail-analysis-large-dataset/data)
- **Geographic Coverage:** United States (USA), United Kingdom (UK), Canada, Germany, Australia
- **Core Attributes:** Customer demographics, order timestamps, shipping & payment methods, order statuses, ratings, product hierarchy, pricing, and geographic locations.

> **Disclaimer:** This dataset was sourced from Kaggle for analytical and portfolio purposes. Its underlying records have not been independently verified as real-world commercial transactions.

---

## 🗂️ Repository Structure

```text
Retail-Analysis/
│
├── DataCuration.ipynb    # Data cleaning, preprocessing, and feature engineering
├── EDA.ipynb             # Univariate, bivariate, and multivariate exploratory analysis
├── README.md             # Project documentation
├── LICENSE               # MIT License
│
└── Dataset/              # Raw and curated dataset directory
```

---

## 🚀 Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com/Osamah-Anmar-Sami/Retail-Analysis.git
cd Retail-Analysis
```

### 2. Install Dependencies
```bash
pip install pandas numpy matplotlib seaborn colorcet
```

### 3. Run the Notebooks
Launch Jupyter Notebook and execute the notebooks in sequential order:
```bash
jupyter notebook
```
1. **`DataCuration.ipynb`** – Cleans raw records, resolves missing/duplicate entries, standardizes data types, and generates analytical features.
2. **`EDA.ipynb`** – Runs statistical summaries and visual exploratory analyses on the curated dataset.

---

---

## 📌 Project Summary

**Retail Sales & Business Performance Analytics** demonstrates an end-to-end approach to transforming raw international retail data into meaningful business insights through **Python-based Data Curation, Exploratory Data Analysis (EDA), and Tableau Business Intelligence**.

The project combines financial and profitability analysis, product performance evaluation, operational analytics, customer segmentation, and cohort retention to provide a comprehensive understanding of retail business performance across five countries.

By analyzing **302,010 orders**, **86,765 customers**, and **772,266 units sold**, the project explores revenue drivers, gross profit margins, purchasing behavior, product demand, operational performance, and customer retention patterns.

The analytical workflow emphasizes data quality, feature engineering, statistical exploration, business KPI development, and interactive data visualization.

**Project Focus:**

Retail Analytics | Data Curation | Exploratory Data Analysis | Financial Analysis | Profitability Analysis | Product Analytics | Customer Segmentation | RFM Analysis | Cohort Analysis | Retention Analysis | Business Intelligence | Python | Pandas | Tableau

---
