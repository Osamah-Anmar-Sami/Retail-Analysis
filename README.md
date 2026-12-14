# Retail Sales & Business Performance Analytics

[![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Curation-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Tableau](https://img.shields.io/badge/Tableau-Interactive%20Dashboard-E97627?logo=tableau&logoColor=white)](https://public.tableau.com/views/AnalysisMultipleCountriesRetailData/AnalysisRetail?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)
[![Correlation One](https://img.shields.io/badge/Correlation%20One-Fellowship%20Portfolio-6C4AB6)](https://www.correlation-one.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## 📌 Project Overview

This project delivers an end-to-end **Data Curation, Exploratory Data Analysis (EDA), and Business Intelligence** workflow using **Python** and **Tableau** on an international retail dataset spanning five countries (`March 2023 – February 2024`).

Covering **302,010 orders**, **86,765 customers**, **772,266 units sold**, and **315 unique products** generating **$87.13M in total revenue**, the analysis uncovers key drivers of profitability, product volume-to-margin trade-offs, operational bottlenecks, customer RFM segments, and monthly cohort retention.

The project is part of my **Data Analytics Portfolio**, developed in connection with my participation in **Correlation One Fellowship Training and Competitions**. It demonstrates the practical application of analytical concepts and technical skills through a comprehensive retail analytics workflow.

🔗 **[Explore the Live Interactive Tableau Dashboard](https://public.tableau.com/views/AnalysisMultipleCountriesRetailData/AnalysisRetail?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)**

---

## 🎓 Portfolio Project & Training Experience

This project is part of my **Data Analytics Portfolio**, developed in connection with my participation in **Correlation One Fellowship Training and Competitions**.

It showcases the practical application of data analytics concepts through an end-to-end business analytics workflow, combining:

- Python-based data curation and preprocessing.
- Exploratory Data Analysis (EDA).
- Statistical analysis and correlation exploration.
- Business KPI development and financial analysis.
- Customer segmentation and RFM modeling.
- Cohort analysis and customer retention.
- Interactive business intelligence reporting using Tableau.

The project demonstrates the ability to transform raw transactional data into meaningful business insights while applying analytical techniques to financial performance, product profitability, customer behavior, and operational performance.

---

## 🎯 Project Objectives

- **Data Curation & Enrichment:** Clean, deduplicate, standardize, and engineer key business metrics (COGS, Gross Profit, Profit Margins, RFM Segments, and Acquisition Cohorts).
- **Financial & Profitability Analysis:** Evaluate revenue, Cost of Goods Sold (COGS), gross profit, and margin performance across product hierarchies.
- **Temporal & MoM Trend Analysis:** Track seasonal, quarterly, monthly, daily, hourly, and Month-over-Month (MoM) sales performance.
- **Geographic Benchmarking:** Compare retail activity across the **USA, Canada, UK, Germany, and Australia** down to the state and city levels.
- **Product Demand & Margin Strategy:** Contrast high-volume categories against high-margin product lines.
- **Operational & Order Fulfillment:** Assess shipping speed preferences, order delivery rates, payment methods, and customer rating distributions.
- **Customer & Cohort Retention:** Segment customers via RFM modeling and track monthly retention rates.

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

🔗 **[View the Interactive Tableau Dashboard](https://public.tableau.com/views/AnalysisMultipleCountriesRetailData/AnalysisRetail?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)**

---

## 🛠️ Tools & Technologies

| Category | Tools & Technologies |
|---|---|
| Programming Language | Python 3.x |
| Data Manipulation & Analysis | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn, Colorcet |
| Business Intelligence | Tableau Public |
| Development Environment | Jupyter Notebook |
| Analytical Techniques | EDA, Correlation Analysis, RFM Analysis, Cohort Analysis |
| Business Analytics | Financial Analysis, Profitability Analysis, Customer Analytics |

---

## 📂 Dataset Information

- **Source:** [Retail Analysis Large Dataset – Kaggle](https://www.kaggle.com/datasets/sahilprajapati143/retail-analysis-large-dataset/data)
- **Publisher:** sahilprajapati143
- **Geographic Coverage:** United States (USA), United Kingdom (UK), Canada, Germany, Australia.
- **Data Granularity:** Transaction-level retail records.
- **Analysis Period:** March 2023 – February 2024.
- **Core Attributes:** Customer demographics, order timestamps, shipping and payment methods, order statuses, ratings, product hierarchy, pricing, and geographic locations.

### Dataset Characteristics

- 302,010 orders.
- 86,765 unique customers.
- 772,266 units sold.
- 315 unique products.
- Five countries.
- Customer and product attributes.
- Transaction and operational information.

> **Data Authenticity Disclaimer:** The dataset was sourced from Kaggle for analytical and portfolio purposes. Its underlying records have not been independently verified as real-world commercial transactions. Therefore, the analytical findings should be interpreted within the context of the supplied dataset rather than as verified real-world retail performance.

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

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Execute the notebooks in the following order:

**1. `DataCuration.ipynb`**

- Handles missing values and duplicate records.
- Standardizes column names and data types.
- Performs data cleaning and preprocessing.
- Creates additional analytical features.
- Develops business metrics, including COGS, gross profit, and profit margins.
- Prepares customer features for RFM segmentation and cohort analysis.

**2. `EDA.ipynb`**

- Performs univariate exploratory analysis.
- Conducts bivariate and multivariate analysis.
- Explores correlations and relationships between variables.
- Examines financial and product performance.
- Analyzes customer purchasing behavior.
- Investigates operational and temporal patterns.

---

## 💡 Key Analytical Areas

| Analytical Area | Business Questions |
|---|---|
| Financial Performance | What are the main revenue, COGS, and gross profit drivers? |
| Profitability Analysis | Which products and categories generate the highest profit margins? |
| Product Analytics | Which products lead in sales volume versus profitability? |
| Temporal Analysis | When does the business experience its highest sales activity? |
| Geographic Analysis | How does retail performance differ across countries and cities? |
| Operational Analytics | What are the most common shipping methods and order statuses? |
| Customer Analytics | Which customers contribute the most to overall revenue? |
| RFM Segmentation | Which customer segments generate the greatest business value? |
| Cohort Analysis | How does customer retention change across acquisition cohorts? |
| Correlation Analysis | Which numerical variables exhibit relationships that may help explain business performance? |

---

## ⚠️ Limitations & Assumptions

- The dataset was obtained from Kaggle, and its underlying records have not been independently verified as real commercial transactions.
- The analysis covers March 2023 through February 2024.
- Financial metrics such as COGS and gross profit depend on the assumptions and methodology used during data curation.
- Customer retention and cohort findings reflect the available observation period and the definitions used in the analysis.
- Correlation does not establish causation.
- Customer segmentation is based on recorded purchasing behavior and does not necessarily represent verified customer characteristics.
- Findings demonstrate analytical techniques and business intelligence capabilities rather than independently validated real-world business outcomes.

---

## 🎓 Fellowship Training & Portfolio Development

This project contributes to my ongoing development in Data Analytics through **Correlation One Fellowship Training and Competitions**.

It demonstrates practical experience in:

- Data preparation and quality improvement.
- Python-based data manipulation and analysis.
- Statistical and exploratory data analysis.
- Business problem-solving and KPI development.
- Customer behavior and profitability analysis.
- Data storytelling and interactive dashboard development.

The project also forms part of my broader Data Analytics portfolio, showcasing the ability to apply analytical methods and visualization tools to business-oriented datasets.

---

## 📌 Project Summary

**Retail Sales & Business Performance Analytics** demonstrates an end-to-end approach to transforming raw international retail data into meaningful business insights through **Python-based Data Curation, Exploratory Data Analysis (EDA), and Tableau Business Intelligence**.

The project combines financial and profitability analysis, product performance evaluation, operational analytics, customer segmentation, and cohort retention to provide a comprehensive understanding of retail business performance across five countries.

By analyzing **302,010 orders**, **86,765 customers**, and **772,266 units sold**, the project explores revenue drivers, gross profit margins, purchasing behavior, product demand, operational performance, and customer retention patterns.

The analytical workflow emphasizes data quality, feature engineering, statistical exploration, correlation analysis, business KPI development, and interactive data visualization.

Developed as part of my Data Analytics portfolio in connection with **Correlation One Fellowship Training and Competitions**, this project demonstrates the practical application of analytical skills to a comprehensive business intelligence use case.

**Project Focus:**

Retail Analytics | Data Curation | Exploratory Data Analysis | Correlation Analysis | Financial Analysis | Profitability Analysis | Product Analytics | Customer Analytics | Customer Segmentation | RFM Analysis | Cohort Analysis | Retention Analysis | Business Intelligence | Python | Pandas | NumPy | Tableau

---

## 🏷️ Project Tags

#RetailAnalytics #RetailBusinessAnalytics #DataAnalytics #DataCuration #ExploratoryDataAnalysis #EDA #CorrelationAnalysis #Python #Pandas #NumPy #Tableau #BusinessIntelligence #FinancialAnalysis #ProfitabilityAnalysis #CustomerAnalytics #CustomerSegmentation #RFMAnalysis #CohortAnalysis #CustomerRetention #SalesAnalysis #ProductAnalytics #DataVisualization #CorrelationOne #FellowshipTraining

---

**Part of my Data Analytics Portfolio | Developed in connection with Correlation One Fellowship Training and Competitions.**
