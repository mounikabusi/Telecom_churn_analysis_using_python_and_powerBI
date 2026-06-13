# 📊 Telecom Customer Churn Analysis

**Python · Power BI · Pandas · Matplotlib · Seaborn**

<img width="1316" height="742" alt="dashboard" src="https://github.com/user-attachments/assets/7025f514-60f5-475a-b969-ded33f1be2c1" />

---

## 🔍 Project Overview

This end-to-end data analysis project investigates why customers leave a telecom provider and quantifies the business impact of churn. Using Python for data cleaning and exploratory analysis and Power BI for interactive dashboarding, the project identifies key customer retention drivers across **7,043 telecom customers**.

**Business Question:**
*Which customer segments are most at risk of churning, and what is the associated revenue impact?*

---

## 📁 Dataset

| Attribute       | Details                               |
| --------------- | ------------------------------------- |
| Source          | Telco Customer Churn Dataset (Kaggle) |
| Records         | 7,043 Customers                       |
| Features        | 21 Columns                            |
| Target Variable | Churn (Yes / No)                      |

---

## 🛠️ Tools & Technologies

| Layer               | Tools                           |
| ------------------- | ------------------------------- |
| Data Cleaning & EDA | Python, Pandas, NumPy           |
| Visualization (EDA) | Matplotlib, Seaborn             |
| Dashboarding        | Power BI Desktop                |
| Feature Engineering | pd.cut()                        |
| Analysis            | Crosstab, GroupBy, Value Counts |

---

## 🔄 Project Workflow

```text
Raw CSV
   ↓
Python (Cleaning + EDA)
   ↓
Cleaned CSV
   ↓
Power BI Dashboard
```

### Step 1 — Data Cleaning

* Resolved blank `TotalCharges` entries using `pd.to_numeric(errors='coerce')`
* Confirmed zero duplicate records
* Verified null value distribution across all columns

### Step 2 — Feature Engineering

* Created **TenureGroup** bands:

  * 0–12 Months
  * 13–24 Months
  * 25–48 Months
  * 49–72 Months

* Created **ChargeGroup** categories:

  * Low
  * Medium
  * High

### Step 3 — Exploratory Data Analysis

* Crosstab analysis across:

  * Contract Type
  * Payment Method
  * Internet Service
  * Senior Citizen Status

* Quantified revenue loss from churned customers

* Performed distribution analysis using:

  * Histograms
  * Box Plots
  * Count Plots

### Step 4 — Power BI Dashboard

* Imported cleaned dataset
* Built interactive dashboard with:

  * KPI Cards
  * Slicers
  * Drill-down capability
  * Business insights

---

## 📈 Key Findings

| Finding                          | Result                                         |
| -------------------------------- | ---------------------------------------------- |
| Overall Churn Rate               | 26.54%                                         |
| Highest-Risk Tenure Cohort       | 0–12 Months → 1,037 churned customers          |
| Monthly Charge Impact            | High: 33.98% churn vs Low: 15.70%              |
| Riskiest Payment Method          | Electronic Check → 45.29% of churned customers |
| Internet Service with Most Churn | Fiber Optic → 1,297 churned customers          |
| Monthly Revenue at Risk          | $139,130                                       |
| Gender Split                     | Nearly Equal (939 Female, 930 Male)            |

---

## 💡 Business Recommendations

### 1. Focus on New Customers

The 0–12 month customer segment accounts for the highest churn volume. Implement onboarding and loyalty campaigns during months 3, 6, and 9.

### 2. Promote Long-Term Contracts

Encourage customers to move from month-to-month plans to annual contracts through discounts and retention offers.

### 3. Review High-Charge Plans

Customers in the high-charge tier exhibit significantly higher churn rates, indicating potential pricing or value concerns.

### 4. Investigate Electronic Check Users

Electronic Check customers represent the largest share of churned customers and may experience payment-related friction.

### 5. Evaluate Fiber Optic Service Quality

Fiber Optic customers account for the largest churn volume and may require service quality assessment.

---

## 📊 Power BI Dashboard

The dashboard includes:

* 📌 4 KPI Cards

  * Total Customers
  * Churned Customers
  * Churn Rate
  * Revenue Risk

* 📌 Contract Type Slicer

  * Month-to-Month
  * One Year
  * Two Year

* 📌 Churned Customers by Gender

* 📌 Churn Rate by Monthly Charges

* 📌 Churned Customers by Tenure Group

* 📌 Churned Customers by Internet Service

* 📌 Churn Rate by Payment Method

---

## 📂 Repository Structure

```text
telecom-churn-analysis/
│
├── churnanalysis.ipynb
├── Telco-Customer-Churn.csv
├── churn_cleaned.csv
├── TelecomChurnDashboard.pbix
├── dashboard.png
└── README.md
```

---

## ▶️ How to Run

### Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn
```

### Launch Notebook

```bash
jupyter notebook churnanalysis.ipynb
```

### Open Power BI Dashboard

1. Open `TelecomChurnDashboard.pbix`
2. Update data source path if required
3. Click **Refresh**
4. Explore the dashboard using slicers

---

## 🤝 Connect

**Busi Mounika**
*Entry-Level Data Analyst*

📧 [mounikabusi1711@gmail.com](mailto:mounikabusi1711@gmail.com)

🔗 LinkedIn | Portfolio
