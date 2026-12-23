# Banking Loan Portfolio & Credit Risk Analysis

### Microsoft Excel | Data Analytics Practice Project

**Business Domain:** Credit Risk, Finance and Banking Operations

## 📌 Project Overview

This project focuses on analysing historical banking loan
data to understand portfolio performance and identify
patterns associated with loan defaults.

Using Microsoft Excel, I developed an interactive dashboard,
calculated portfolio KPIs, analysed credit risk across
different borrower segments, and documented business insights.

## 🎯 Business Problem

Financial institutions need to understand historical loan
default patterns to monitor credit risk effectively.

This project explores the following questions:

- Which credit grades have higher default rates?
- How do default rates differ across income groups?
- Which loan purposes show higher historical risk?
- How does default performance vary across states?
- What insights can support better portfolio monitoring?

## 🛠️ Tools and Techniques

**Tool:** Microsoft Excel

**Techniques:**
- Data Cleaning and Preparation
- IF, IFS, AND, OR Logic
- SUMIFS, COUNTIFS, AVERAGEIFS
- XLOOKUP
- PMT Function
- What-If Analysis
- Data Validation
- Power Query
- PivotTables
- PivotCharts
- Conditional Formatting
- Lookup Tables
- Interactive Slicers
- Timeline Filtering
- KPI Calculations
- Financial Analysis
- Dashboard Development

## 📊 Portfolio Overview

| KPI | Value |
|---|---:|
| Total Loans | 38,576 |
| Total Loan Amount | $435.8M |
| Closed Loans | 37,478 |
| Defaulted Loans | 5,333 |
| Historical Default Rate | 14.2% |
| Defaulted Loan Amount | $65.5M |
| Average Interest Rate | 12.0% |
| High-Risk Loans | 5,048 |

The historical default rate is calculated using closed loans.

**Default Rate = Defaulted Loans / Closed Loans × 100**

The defaulted loan amount represents loan amounts associated
with defaulted records, not necessarily actual financial losses.

## 📈 Dashboard Features

The interactive Excel dashboard includes:

- Portfolio KPI summaries
- Default Rate by Credit Grade
- Default Rate by Loan Purpose
- Default Rate by Income Band
- State-wise Default Rate Analysis
- Interactive Slicers
- Date Timeline Filtering

These visualizations help users explore historical
credit risk patterns across different loan segments.

## 🔍 Key Findings

### 1. Credit Grade and Default Risk

Historical default rates increase across credit grades.

- Grade A: 5.7%
- Grade G: 33.1%

Lower credit grades showed higher observed default rates.

### 2. Loan Purpose Analysis

Small-business loans recorded a historical default
rate of 26.7%, higher than several other loan categories.

### 3. Income-Based Analysis

Borrowers in the lowest income group showed a
default rate of 17.7%.

Borrowers earning above $100K showed a
default rate of 10.7%.

This indicates an association between income bands
and historical default patterns in the analysed dataset.

### 4. Credit Risk Segmentation

Credit grades were grouped using analyst-defined
historical default-rate thresholds:

| Risk Band | Default Rate |
|---|---|
| Low | Below 10% |
| Medium | 10% to below 20% |
| High | 20% or above |

These classifications are designed for exploratory
analysis and are not validated lending risk standards.

## 🧮 Loan EMI Calculator

The workbook also includes a loan EMI calculator.

Users can enter:

- Loan Amount
- Annual Interest Rate
- Loan Term
- Credit Grade

The calculator estimates:

- Monthly EMI
- Total Repayment
- Total Interest

It also includes comparisons across different interest
rates and loan terms.

## 💡 Business Recommendations

Based on the descriptive analysis:

1. Monitor credit grades with higher historical default rates.
2. Investigate loan categories showing elevated default rates.
3. Consider affordability indicators alongside other risk factors.
4. Use portfolio segmentation to support risk monitoring.
5. Validate findings before making lending-policy decisions.

## ⚠️ Project Limitations

- This project is based on historical loan data.
- Current loans are excluded from closed-loan default rates.
- Risk thresholds were defined for exploratory analysis.
- Observed relationships do not establish causation.
- The analysis does not predict future defaults.
- Actual financial losses cannot be established from
  original loan amounts alone.

## 📁 Workbook Structure

| Worksheet | Purpose |
|---|---|
| Dashboard | Interactive portfolio visualizations |
| KPIs | Portfolio and credit-grade metrics |
| Pivots | PivotTable-based analysis |
| EMI_Calculator | Loan repayment calculations |
| Risk_Analysis | Findings and recommendations |
| Lookup | Credit-grade risk classifications |
| Bank_loan_data | Prepared analytical dataset |
| Raw_data | Original dataset |

## 📚 Dataset

The dataset source and redistribution permissions
are being verified before the workbook is published.

## 🚀 Learning Outcomes

Through this practice project, I strengthened my understanding of:

- Preparing structured datasets for analysis
- Creating PivotTables and KPI summaries
- Building interactive Excel dashboards
- Analysing historical credit risk patterns
- Communicating findings and recommendations
- Developing Excel-based financial calculations

## 👨‍💻 Author

**Chetan Shankar Landge**

Aspiring Data Analyst | B.Sc. Computer Science Graduate

[Connect with me on LinkedIn](https://linkedin.com/in/chetan-landge-85026629a)

---

*This is a personal learning project created to develop
practical data analytics skills.*
