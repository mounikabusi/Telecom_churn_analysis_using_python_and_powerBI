# 📊 Telecom Customer Churn Analysis

Python · Power BI · Pandas · Matplotlib · Seaborn

<img width="1316" height="742" alt="dashboard" src="https://github.com/user-attachments/assets/7025f514-60f5-475a-b969-ded33f1be2c1" />



## 🔍 Project Overview

This end-to-end data analysis project investigates why customers leave a telecom provider and quantifies the business impact of churn. Using Python for data cleaning and exploratory analysis, and Power BI for interactive dashboarding, the project surfaces four key retention triggers across 7,043 customer records.

Business Question: Which customer segments are most at risk of churning, and what is the revenue impact?


## 📁 Dataset

DetailInfoSourceTelco Customer Churn — KaggleRecords7,043 customersFeatures21 columns (demographics, services, billing, churn label)Target VariableChurn (Yes / No)


## 🛠️ Tools & Technologies

LayerToolsData Cleaning & EDAPython · Pandas · NumPyVisualization (EDA)Matplotlib · SeabornDashboardPower BI DesktopSegmentationpd.cut() for tenure and charge bandingAnalysisCrosstab · GroupBy · Value Counts


## 🔄 Project Workflow

Raw CSV  →  Python (Clean + EDA)  →  Cleaned CSV  →  Power BI Dashboard

Step 1 — Data Cleaning (Python)


Resolved blank TotalCharges entries using pd.to_numeric(errors='coerce')
Confirmed zero duplicate rows
Verified null distribution across all 21 columns


Step 2 — Feature Engineering (Python)


Created TenureGroup bands using pd.cut(): 0–12, 13–24, 25–48, 49–72 months
Created ChargeGroup bands: Low / Medium / High monthly charges


Step 3 — Exploratory Analysis (Python)


Crosstab analysis across Contract type, Payment Method, Internet Service, Seniority
Revenue loss quantification from churned customers
Distribution analysis via histograms, box plots, count plots


Step 4 — Dashboard (Power BI)


Imported cleaned data
Built 7 visuals with slicers, KPI cards, and drill-down capability


---
## 📈 Key Findings

### FindingMetric
1.Overall churn rate26.54%
2.Highest-risk tenure cohort0–12 months → 1,037 churned (55% of all churned)
3.Churn rate by high monthly charges33.98% vs 15.70% for low-charge customers
4.Riskiest payment method is Electronic check → 45.29% of churned revenue
5.Riskiest internet serviceFiber Optic → 1,297 churned vs 459 DSL
6.Monthly revenue at risk$139,130 MRR from churned customers
7.Gender split of churnNearly equal — 939 Female, 930 Male

---
## 💡 Business Recommendations


1.Target new customers in their first year — 0–12 month cohort churns at the highest rate; launch onboarding loyalty programs at months 3, 6, and 9
2.Incentivize annual contract upgrades — month-to-month customers have the highest churn; offer discounts for switching to 1- or 2-year contracts
3.Review pricing for high-charge customers — 33.98% churn rate among high-charge tier suggests perceived value mismatch
4.Investigate Electronic check experience — 45.29% of churned revenue comes from this payment method; explore friction in the payment process
5.Audit Fiber Optic service quality — disproportionately high churn among Fiber Optic users may indicate service reliability issues

---

## 📊 Power BI Dashboard

The interactive dashboard includes:


4 KPI Cards — Total Customers, Churned Customers, Churn Rate, Revenue Risk
Contract-type slicer — filter entire dashboard by Month-to-month / One year / Two year
Churned Customers by Gender — bar chart (939F vs 930M)
Churn Rate by Monthly Charges — horizontal bar (High 33.98% / Medium 28.97% / Low 15.70%)
Churned Customers by TenureGroup — bar chart with counts per cohort
Churn Customers by Internet Service — grouped bar (DSL vs Fiber Optic vs No service)
Churn Rate by Payment Method — treemap (Electronic check 45.29% dominant)


---
## ▶️ How to Run

Python Notebook

bash# Install dependencies
pip install pandas numpy matplotlib seaborn

# Launch notebook
jupyter notebook churnanalysis.ipynb

---


---
## 🤝 Connect

Busi Mounika · Entry-Level Data Analyst

📧 mounikabusi1711@gmail.com
