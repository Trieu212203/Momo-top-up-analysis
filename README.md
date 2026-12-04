# MoMo Top-up User Behavior Analysis

## Project Overview

This project analyzes **top-up transactions on the MoMo e-wallet platform** to identify **user behavior patterns and transaction trends**.

The analysis transforms raw transaction data into structured **analytics-ready datasets (Data Marts)** using **Python & Pandas** to support behavioral insights and interactive dashboard visualization.

The project follows a typical **data analytics workflow** including data exploration, data cleaning, feature engineering, and analytics mart construction.

---

## Key Business Insights

* **Growth comes from more users, not higher frequency:** monthly transactions grew +26% from January (999) to December (1,255), with active users growing at the same pace. Transactions per active user stay at ≈1.0 every month.

* **Top-up for others (`Mua hộ`) is the most valuable behavior:** only 17% of transactions, but 38% of revenue, with an AOV of ≈113K VND vs ≈39K for self top-ups.

* **Commission rate matters as much as volume:** Viettel has 50% of transactions and 52% of GMV but only 38% of revenue (2% commission), while Vinaphone turns 18% of GMV into 26% of revenue (4% commission).

* **Top-up amounts follow fixed denominations:** 10K, 20K, 50K and 100K make up 88% of transactions; amounts ≤50K are 78% of transactions but only 41% of revenue.

* **Proposed cashback increase is not viable:** raising cashback to 2–3% leaves Viettel with 0% margin and would need 3–4× GMV on the other carriers just to keep current net revenue.

> **Data caveat:** 99.2% of users appear only once in 2020, so the dataset cannot support conclusions about loyalty, retention or churn.

*For detailed analysis and recommendations see the [Insights Report](Reports/Insights.md).*

---

## Dashboard Preview

> The screenshots below were taken before the latest data-cleaning fixes. Refresh `visualization.pbix` with the rebuilt marts to get the corrected KPIs (e.g. 13,494 transactions, 13,389 users, 694.3M GMV).

### 1. Monthly Performance
![Monthly Performance](Dashboard/Monthly_performance.png)

### 2. User Behavior
![User Behavior](Dashboard/User_behavior.png)

### 3. Merchant Analysis
![Merchant Analysis](Dashboard/Merchant_analysis.png)

---

## Project Objectives

* Understand **user top-up behavior**
* Identify **transaction patterns**
* Analyze **monthly transaction performance**
* Build **analytics datasets for dashboard visualization**

---

## Analytics Pipeline

| Stage                   | Description                                                         | Notebook                        |
| ----------------------- | ------------------------------------------------------------------- | ------------------------------- |
| Data Understanding      | Explore dataset structure, inspect missing values, detect anomalies | `01_data_understanding.ipynb`      |
| Data Cleaning           | Parse dates, fix typo years, de-duplicate users, standardize values | `02_data_cleaning.ipynb`           |
| Feature Engineering     | Join commission rates, compute revenue, add `Type_user`             | `03_feature_engineering.ipynb`     |
| Analytics Mart Building | Transform processed data into dimensional datasets for visualization| `04_building_analytics_mart.ipynb` |

---

## Project Structure

```
momo_topup_analysis/
│
├── Dashboard/               <- Power BI files and exported visuals
│   ├── Merchant_analysis.png
│   ├── Monthly_performance.png
│   ├── User_behavior.png
│   ├── visualization.pbix   <- Interactive Power BI dashboard file
│   └── visualization.pdf    <- Exported report for quick review
│
├── Data/                    <- Not tracked in git (see .gitignore)
│   ├── raw/                 <- Original workbook: momo_top_up.xlsx
│   ├── processed/           <- Cleaned and transformed data
│   └── mart/                <- Final tables ready for Power BI
│
├── Notebooks/               <- Jupyter notebooks for ETL and EDA
│   ├── 01_data_understanding.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_feature_engineering.ipynb
│   └── 04_building_analytics_mart.ipynb
│
├── Reports/                 <- Documentation and findings
│   └── Insights.md          <- Detailed business insights and recommendations
│
├── .gitignore               <- Specifies intentionally untracked files to ignore
└── README.md                <- The top-level README for developers/viewers
```
### How to run

1. Put the source workbook at `Data/raw/momo_top_up.xlsx` (the `Data/` folder is not committed).
2. Run the notebooks in order `01` → `04` from inside `Notebooks/`. Notebook 02 writes `Data/processed/`, notebook 03 writes `Data/processed/final.csv`, notebook 04 writes the marts to `Data/mart/`.

---
## Data Architecture

The project follows a layered analytics structure:

| Layer | Description |
| :--- | :--- |
| **Raw Data** | Original transaction dataset |
| **Clean Data** | Data after preprocessing and validation |
| **Feature Layer** | Engineered features for analysis |
| **Analytics Mart** | Aggregated datasets used for BI dashboards |
---

## Key Analytical Focus

The analysis focuses on identifying:

* **Monthly transaction and revenue trends**
* **Top-up behavior** (denominations, top-up for others vs. self top-up)
* **Carrier performance** (volume vs. commission rate)
* **Revenue distribution by user segment** (age, gender, location)
* **Cashback policy what-if**

---

## Key Metrics

| Metric | Description |
| :--- | :--- |
| **Total Transactions** | Total number of top-up transactions |
| **Total GMV** | Total top-up amount (VND) |
| **Total Revenue** | MoMo commission revenue = `Amount × Rate_pct / 100` (before cashback) |
| **Average Order Value (AOV)** | Average value per transaction |
| **ARPU** | Revenue per active user (≈ revenue per transaction here, since users have ≈1 transaction) |
| **Take Rate** | Revenue / GMV (depends on the carrier mix) |
| **Active Users** | Distinct users with at least one transaction in the period |

---

## Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626.svg?&style=for-the-badge&logo=Jupyter&logoColor=white) ![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
