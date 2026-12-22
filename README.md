# Churn Analysis & Customer Intelligence

An end-to-end Python data analytics project that identifies why customers cancel their subscriptions, quantifies revenue at risk, and uncovers high-risk segments across plans, contracts, geography, and support interactions.

> **Note:** This project uses **synthetic data** created for demonstration and portfolio purposes—no real customer records are included.

## Business Objectives
* **Quantify Customer Attrition:** Track overall churn rate, retention rate, and monthly cancellation trends.
* **Protect Revenue:** Calculate Average Revenue Per User (ARPU) and monthly revenue at risk from churned accounts.
* **Identify High-Risk Segments:** Pinpoint churn patterns across plan types (`Basic`, `Standard`, `Premium`), contract types (`Monthly`, `Annual`), states, and churn risk tiers (`low`, `med`, `high`).
* **Evaluate Support Impact:** Measure how customer complaints and support escalations correlate with cancellations.
* **Enable Downstream Reporting:** Export a clean, unified dataset (`exported_churn_data.csv`) ready for BI dashboards or further modeling.

## Key Insights (from the synthetic dataset)
* **Overall Attrition:** 28.57% of customers churned, while 71.43% were retained.
* **Plan Type Impact:** **Basic** plan users experienced the highest churn at **60.00%**, compared to **22.22%** for Standard and **14.29%** for Premium.
* **Revenue Exposure:** Average Revenue Per User (ARPU) is **18.85**, with **73.94** in monthly charges tied up as revenue at risk from churned accounts.
* **Support Escalations Drive Churn:** With a **19.05%** escalation rate and **0.43** average complaints per user, support escalations show a strong positive correlation with churn (**0.77**).
* **Contract & Risk Correlation:** Monthly contracts and higher churn risk scores strongly align with cancellations, as confirmed by the correlation heatmap.

## Workflow
1. **Data Ingestion:** Load relational tables (`db_customer`, `db_subscription`, `db_support`) from a SQLite database (`customer_churn.db`), with an optional utility script to convert `customer_churn_data_raw.xlsx` into SQLite.
2. **Data Cleaning:** Rename and drop unused columns, parse date fields, standardize gender labels, and impute missing countries using state-to-country mapping.
3. **Feature Engineering & Merging:** Create `churn_flag`, `tenure_days`, `complaint_count`, and `churn_risk` tiers; deduplicate support records; merge into a single DataFrame; and export to `exported_churn_data.csv`.
4. **Analysis & Visualization:** Compute KPIs, build pivot tables, and generate charts (monthly churn trend, churn by plan/state, correlation heatmap with ordinal encoding, pairplot, and faceted catplot).

## Tech Stack
* **Language:** Python 3.x
* **Libraries:** `pandas`, `numpy`, `matplotlib`, `seaborn`, `sqlite3`, `openpyxl`

## Getting Started
```bash
# Install required packages
pip install pandas numpy matplotlib seaborn openpyxl

# Run the analysis script
python churn_analysis.py
