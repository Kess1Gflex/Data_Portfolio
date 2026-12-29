# Hi, I'm Blessing Ogburogho 👋

**Business & Data Analyst** based in Lagos, Nigeria.

I turn messy data into actionable insights that support better business decisions. My work focuses on identifying business problems, investigating their underlying causes, and translating analytical findings into practical recommendations.

This repository showcases three end-to-end analytical projects, each demonstrating my approach to solving real-world business problems using data.

> All datasets are synthetic and designed to demonstrate analytical methods, not actual company performance.

---

## 📂 Projects

| # | Project | Business Question | Key Finding | Tools |
|---|---|---|---|---|
| 1 | [**Margin Leakage Analysis**](./#margin-leakage-analysis) | Why is profit margin lower than expected, and how can discount-driven losses be reduced? | Junior reps discount 28.11% compared with approximately 9% for other tiers. A targeted 15% discount cap models **+$812,975 in additional profit over 18 months**. | Excel, Google Sheets, Power BI, DAX |
| 2 | [**A/B Test: Progress Bar for AI Video Exports**](https://github.com/Kess1Gflex/ab-test-video-export-progress-bar) | Does displaying a progress bar improve successful video exports? | Completion increased from **68.2% to 72.6%**, representing a 4.4-percentage-point improvement. | Python, pandas, SciPy, statsmodels |
| 3 | [**Checkout Funnel Leakage & Incident RCA**](https://github.com/Kess1Gflex/ecommerce-funnel-incident-rca) | Why did mobile checkout conversion collapse following a software release? | Mobile conversion fell from **29.34% to 1.08%**, with the investigation tracing the issue to Apple Pay token failures on iOS 18.1, representing approximately $52.2K in lost GMV. | BigQuery, GoogleSQL, Python |

---

## 🔍 Project Summaries

### 1. Margin Leakage Analysis: Finding and Fixing Discount-Driven Profit Loss

Investigated discount-driven profit leakage across 2,500 B2B software deals to identify the representatives, products and business segments responsible for reduced profitability.

The analysis revealed that Junior sales representatives accounted for $2.92M (59%) of total discount leakage, with an average discount rate of 28.11%, compared with approximately 9% for other representative tiers.

Developed a churn-adjusted discount policy simulator to evaluate alternative pricing controls and estimate potential profit recovery.

**Key Result:** A targeted 15% discount cap for Junior representatives models an additional **$812,975 in profit over 18 months**, assuming a 10% churn rate on affected deals.

**Deliverables:**
- Interactive four-page Power BI dashboard.
- Google Sheets financial model.
- Root-cause analysis and policy sensitivity simulator.
- Deal-level financial investigation.

👉 **[Explore the project and dashboard](./#margin-leakage-analysis)** · [View Google Sheets Model](https://docs.google.com/spreadsheets/d/1A_ZGvrQZ8tUCv2smoLl0nm-bSV7d4l0YW6487r0_qJ0/edit?usp=sharing)

---

### 2. A/B Test: Progress Bar for AI Video Exports

Investigated whether introducing a progress bar during AI video exports improves successful export completion.

The analysis covered experiment planning, sample size estimation, data cleaning, duplicate detection, cross-group contamination checks and split-fairness validation.

A two-proportion z-test was used to evaluate the primary completion metric, while t-tests and Mann-Whitney tests were applied to investigate render-time guardrails.

**Key Result:** Export completion increased from 68.2% to 72.6%, an improvement of 4.4 percentage points.

**Tools:** Python, pandas, SciPy, statsmodels.

👉 [Read the full case study](https://github.com/Kess1Gflex/ab-test-video-export-progress-bar)

---

### 3. Checkout Funnel Leakage & Incident Root Cause Analysis

Investigated a significant decline in mobile checkout conversion following a software release.

The project involved a six-step SQL investigation using BigQuery and GoogleSQL to identify where users abandoned the checkout process and determine the underlying technical issue.

The analysis included:

- Data pipeline auditing.
- Funnel drop-off analysis using SQL window functions.
- Pre-incident performance baselines.
- Device-level conversion segmentation.
- Hourly time-series investigation.
- Error-log analysis and root-cause identification.

**Key Result:** Mobile checkout conversion dropped from 29.34% to 1.08%. The investigation traced the issue to Apple Pay token failures on iOS 18.1, resulting in approximately $52.2K in lost GMV.

The project concludes with recommended remediation measures and a circuit-breaker alert design.

**Tools:** BigQuery, GoogleSQL, Python.

👉 [Read the full case study](https://github.com/Kess1Gflex/ecommerce-funnel-incident-rca)

---

## 🛠️ Technical Skills

| Category | Skills and Tools |
|---|---|
| Data Analysis | Exploratory Data Analysis, Root Cause Analysis, Business Analysis, A/B Testing |
| Spreadsheets | Microsoft Excel, Google Sheets, Pivot Tables, Financial Modelling |
| Business Intelligence | Power BI, DAX, Power Query, Dashboard Development |
| Programming | Python, pandas, NumPy |
| Statistics | Hypothesis Testing, Statistical Significance, Sample Size Estimation, Sensitivity Analysis |
| SQL & Databases | SQL, GoogleSQL, BigQuery |
| Data Visualisation | Power BI, Matplotlib, Seaborn |

---

## 📊 My Analytical Approach

I approach analytical problems through a structured process:

1. **Understand the Business Problem:** Identify the business objective and define the questions the analysis needs to answer.
2. **Explore and Audit the Data:** Examine data quality, missing values, duplicates, inconsistencies and potential biases.
3. **Investigate the Root Cause:** Use SQL, Python, statistical methods and analytical techniques to identify patterns and underlying drivers.
4. **Translate Findings into Insights:** Connect analytical results to business performance and operational challenges.
5. **Recommend Actions:** Present practical, evidence-based recommendations that support informed decision-making.

---

## 🎯 Career Interests

I'm interested in opportunities involving:

- Business Intelligence and Reporting.
- Data Analytics.
- Product and Customer Analytics.
- Business Performance Analysis.
- Experimentation and Data-Driven Decision Making.

---

## 📬 Connect With Me

**Blessing Ogburogho**  
Business & Data Analyst | Lagos, Nigeria

[LinkedIn](https://www.linkedin.com/in/ogburogho-blessing-22376b23a/) · [GitHub](https://github.com/Kess1Gflex)

*Turning data into insights, insights into decisions, and decisions into measurable business value.*
