# 📊 Credit Risk Analysis Dashboard using Power BI

## 📌 Project Overview

The **Credit Risk Analysis Dashboard** is an interactive Business Intelligence solution developed using **Power BI** to analyze borrower credit profiles and identify potential loan default risks. The project transforms raw loan data into meaningful business insights through data cleaning, DAX calculations, interactive visualizations, risk scoring, predictive analysis, and Row-Level Security (RLS).

This dashboard enables financial institutions to monitor borrower behavior, evaluate creditworthiness, and support data-driven lending decisions.

---

## 🎯 Project Objectives

- Analyze borrower financial behavior and loan repayment patterns.
- Identify key factors influencing loan defaults.
- Compare borrower characteristics across different loan categories.
- Build an interactive dashboard for credit risk monitoring.
- Create a custom Risk Score to identify high-risk borrowers.
- Perform What-if Analysis to simulate interest rate changes.
- Implement Row-Level Security (RLS) for secure reporting.

---

## 📂 Dataset Information

The dataset contains borrower-level financial and loan information, including:

- Person Income
- Loan Amount
- Interest Rate
- Loan Status
- Employment Length
- Home Ownership
- Loan Intent
- Credit History Length
- Previous Default History
- Loan Percentage of Income

The objective is to evaluate borrower creditworthiness and understand the factors that contribute to loan defaults.

---

## 🛠️ Tools & Technologies

- **Power BI Desktop**
- **Power Query**
- **DAX (Data Analysis Expressions)**
- **Data Modeling**
- **Interactive Dashboard Design**
- **What-if Parameters**
- **Row-Level Security (RLS)**

---

## 🧹 Data Cleaning & Preparation

The dataset was prepared before visualization by performing the following preprocessing steps:

- Verified and corrected data types.
- Handled missing and inconsistent values.
- Created employment length bins for better analysis.
- Built calculated columns and DAX measures.
- Created a custom Risk Score.
- Generated simulated geographic data for map visualization.
- Prepared a clean and structured dataset for dashboard reporting.

---

## 📊 Dashboard Features

### 📈 KPI Analysis
- Average Borrower Income
- Average Loan Amount
- Default Rate

### 🏠 Loan Status Analysis
Compared loan repayment behavior across different home ownership categories to identify financially vulnerable borrower groups.

### 💼 Employment Length Analysis
Analyzed the relationship between work experience and loan default probability.

### 🎯 Loan Intent Segmentation
Compared borrower income and loan amount across loan purposes such as:
- Education
- Medical
- Personal
- Venture
- Home Improvement
- Debt Consolidation

### 📉 Time Series Analysis
Analyzed the relationship between credit history length and default trends.

### 📊 What-if Analysis
Simulated interest rate changes to evaluate their impact on projected loan default risk.

### 🌍 Geographic Analysis
Created simulated geographic regions to demonstrate regional loan distribution using map visualization.

### ⚠️ Risk Score Analysis
Developed a custom Risk Score using:
- Loan Percentage of Income
- Employment Length
- Previous Default History

Conditional formatting was applied to classify borrowers into:
- 🟢 Low Risk
- 🟡 Medium Risk
- 🔴 High Risk

### 🔒 Row-Level Security (RLS)
Implemented Row-Level Security to restrict dashboard access based on user roles and ensure secure reporting.

---

## 📈 Key Business Insights

- The overall loan default rate is approximately **21%**, indicating a significant level of credit risk.
- Borrowers with shorter employment history show a higher likelihood of default.
- Home ownership status plays an important role in borrower repayment behavior.
- Credit history length significantly influences loan repayment performance.
- Loan purpose impacts both borrowing patterns and credit risk.
- Higher interest rates increase projected default probability.
- Risk Score analysis identifies borrowers who require additional credit evaluation before loan approval.

---

## 💡 Business Recommendations

- Strengthen credit evaluation for high-risk borrowers.
- Use Risk Score as part of the loan approval process.
- Consider employment stability and previous default history alongside borrower income.
- Monitor the impact of changing interest rates using predictive analysis.
- Continuously track borrower risk through interactive dashboards.
- Expand predictive risk modeling to improve lending decisions.

---


## 📁 Repository Structure

```text
Credit-Risk-Analysis-Dashboard/
│
├── Dataset/
│   └── Credit_Risk_Dataset.xlsx
│
├── Dashboard/
│   └── Credit Risk Analysis.pbix
│
├── Images/
│   └── Credit Risk Dashboard.png
│
├── Presentation/
│   └── Credit Risk Analysis Presentation.pptx
│
├── README.md
│
└── LICENSE
```

---

## 🚀 Skills Demonstrated

- Data Cleaning
- Data Transformation
- Power Query
- DAX Calculations
- Data Modeling
- Interactive Dashboard Development
- KPI Design
- Business Intelligence
- Financial Data Analysis
- Credit Risk Analysis
- Data Visualization
- Predictive Analytics
- What-if Analysis
- Row-Level Security (RLS)
- Business Insights
- Data Storytelling

---


## 👩‍💻 Author

**Aparna Shrivastava**

**Aspiring Data Analyst**


⭐ **If you found this project useful, please consider giving it a Star!**
