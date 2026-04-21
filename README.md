# 🏦 Loan Default Risk Analysis — Power BI Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Kaggle](https://img.shields.io/badge/Dataset-Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)

---

## 📌 Project Overview

This project analyses **255,347 borrower records** to identify loan default risk patterns across employment type, credit score, income, age group, loan purpose, and marital status.

Built as a 2-page interactive Power BI dashboard using **9 custom DAX measures** — designed to help financial institutions understand which borrower profiles carry the highest default risk.

---

## 🎯 Business Problem

> *Which borrower segments are most likely to default, and what financial and demographic factors drive that risk?*

Banks and NBFCs need to identify high-risk loan applicants before disbursement. This dashboard provides a data-driven view of default patterns across the entire borrower portfolio.

---

## 📊 Dashboard Pages

### Page 1 — Loan Default & Overview
<img width="1525" height="856" alt="Loan_Default_ _Overview" src="https://github.com/user-attachments/assets/4eb46724-da7c-46d1-aa26-30382dfabb56" />


| Visual | Insight |
|--------|---------|
| Loan Amount by Purpose | Home loans highest at ₹6,545M |
| Average Income by Employment Type | Full-time earners avg ₹82,890 vs Unemployed ₹82,272 |
| Default Rate by Employment Type | Unemployed 14% vs Full-time 9% |
| Average Loan by Age Group | Adults highest at ₹127,901 |
| Default Rate by Year (2013–2018) | Peak 11.75% in 2016, trough 11.50% in 2014 |

---

### Page 2 — Applicant Demographics & Financial Profile
<img width="1528" height="854" alt="Applicant_Demographic_ _Financial_Profile" src="https://github.com/user-attachments/assets/1bdd849b-a87a-4eab-bd32-d066ae5ed17c" />


| Visual | Insight |
|--------|---------|
| Median Loan by Credit Score Category | Low credit score borrowers take MORE (₹128,603) than High (₹127,194) |
| Credit Score Bins by Age Group & Marital Status | Single adults lead at ₹128.75K (8.43%) |
| Total Loan — Adults by Credit Score | Medium & High credit both at ₹4.6bn |
| Loans by Education Type | Bachelor's holders take most loans (64,366) |
| Loan Amount — Middle Age Adults by Dependents | Near-equal split between has/no dependents |

---

## 🔑 Key Findings

```
Overall Default Rate          →  11.61%
Unemployed Default Rate       →  14%      (highest risk group)
Full-time Default Rate        →  9%       (lowest risk group)
Risk Gap                      →  56% higher for unemployed vs full-time

Default Rate Peak             →  11.75%  (2016)
Default Rate Trough           →  11.50%  (2014)

Low Credit Score Median Loan  →  ₹128,603  ⚠️ highest — counterintuitive
High Credit Score Median Loan →  ₹127,194  — lower than low credit
```

### ⚡ Standout Insight
**Low credit score borrowers are taking LARGER loans than high credit score borrowers.** This is a significant risk indicator — lenders may be approving larger amounts for risky applicants. This pattern warrants deeper investigation by risk teams.

---

## 🛠️ DAX Measures Built

| Measure | Purpose |
|---------|---------|
| `Default Rate by Employment Type` | % defaults within each employment group |
| `Default Rate by Year` | YOY default rate trend using time intelligence |
| `Average Income by Employment Type` | Avg income per employment category |
| `Average Loan by Age Group` | Avg loan amount across age segments |
| `Loan Amount by Purpose` | Total loan value per loan purpose |
| `Median by Credit Score Bins` | Median loan by credit score category |
| `Total Loan (Credit Bin)` | Total loans by credit score segment |
| `Total Loan Amount (Middle Age Adults)` | Segment-specific loan totals |
| `Loans by Education Type` | Count of loans by education level |

---

## 📁 Repository Structure

```
Loan-Default-Analysis/
│
├── 📊 Loan_defaulter.pbix          ← Power BI file (open in Power BI Desktop)
├── 📄 README.md                    ← This file
├── Loan_Default_&_Overview.png
└──  page2_applicant_demographics.png

```

---

## 🚀 How to Run

1. Download and install **[Power BI Desktop](https://powerbi.microsoft.com/desktop/)** (free)
2. Clone or download this repository
3. Open `Loan_defaulter.pbix` in Power BI Desktop
4. All data is embedded — no additional setup required
5. Interact with slicers and visuals on both pages

---

## 📦 Dataset

- **Source:** Kaggle — Loan Default Dataset
- **Rows:** 255,347 borrower records
- **Columns:** 14 variables — Age, CreditScore, Default, DTIRatio, Education, EmploymentType, HasCoSigner, HasDependents, HasMortgage, Income, InterestRate, LoanAmount, LoanPurpose, LoanTerm, MaritalStatus, MonthsEmployed, NumCreditLines
"Dataset available on Kaggle — Loan Default Dataset"
https://www.kaggle.com/datasets/nikhil1e9/loan-default
---

## 💡 Skills Demonstrated

- Power BI dashboard design (multi-page, themed)
- Advanced DAX — CALCULATE, DIVIDE, FILTER, ALLEXCEPT, VAR, time intelligence
- Power Query — data type correction, column transformation
- Exploratory Data Analysis (EDA)
- Financial risk analytics
- Data storytelling for non-technical stakeholders

---

## 👤 Author

**Manmeet Babbar**  
BCA Student | Data Analyst Fresher | Power BI · SQL · Excel  
📧 manmeetbabbar686@gmail.com  
🔗 [LinkedIn](https://www.linkedin.com/in/manmeet-babbar-820620367)  
💻 [GitHub](https://github.com/manmeetb-04)

---

*Built as part of a data analytics learning portfolio — April 2026*
