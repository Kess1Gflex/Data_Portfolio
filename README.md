# Hi, I’m Blessing Ogburogho 👋

**Business & Data Analyst** based in Lagos, Nigeria.

I turn messy data into decisions people can act on. This repository is the front door to my portfolio: three end-to-end projects that each go from raw data to a clear recommendation.

> All datasets are synthetic and built to demonstrate method, not real company performance.

---

## 📂 Projects

| # | Project | Question it answers | Headline result | Tools |
|---|---------|--------------------|-----------------|-------|
| 1 | [**Margin Leakage Analysis**](https://github.com/Kess1Gflex/b2b-saas-margin-leakage-analysis) | Why is net margin lower than the cost structure suggests (69.3%), and how do we recover it? | Junior reps discount 28.1% vs about 9% for other tiers. A Junior-only 15% cap models **+$813K over 18 months (about +$542K annualised)**. | Excel, Google Sheets |
| 2 | [**A/B Test: Progress Bar for AI Video Exports**](https://github.com/Kess1Gflex/ab-test-video-export-progress-bar) | Does a progress bar help more users finish exporting? | Completion rose **68.2% → 72.6%** (+4.4 pts). Ship it, then monitor render times. | Python, pandas, SciPy, statsmodels |
| 3 | [**Checkout Funnel Leakage & Incident RCA**](https://github.com/Kess1Gflex/ecommerce-funnel-incident-rca) | Why did mobile checkout conversion collapse after a release? | Mobile conversion fell **29.34% → 1.08%**, traced to Apple Pay token failures on iOS 18.1 (about $52.2K lost GMV). | BigQuery, GoogleSQL, Python |

---

## 🔍 Project summaries

### 1. Margin Leakage Analysis
Investigated why net profit margin was compressed at 69.3% across 2,500 B2B software deals. Isolated the leak to rep-tier discounting behaviour rather than customer segment or deal size, and built a churn-adjusted discount-cap simulator with a sensitivity matrix (the policy stays profitable until churn reaches roughly 18–19%).
👉 [Read the case study](https://github.com/Kess1Gflex/b2b-saas-margin-leakage-analysis) · [Live model](https://docs.google.com/spreadsheets/d/1A_ZGvrQZ8tUCv2smoLl0nm-bSV7d4l0YW6487r0_qJ0/edit?usp=sharing)

### 2. A/B Test Analysis
Planned, audited and analysed an experiment: break-even lift and sample size planning, data cleaning (duplicates, users in both groups, invalid values), a split-fairness check, a two-proportion z-test on the primary metric, and t-test plus Mann-Whitney on the render-time guardrail.
👉 [Read the case study](https://github.com/Kess1Gflex/ab-test-video-export-progress-bar)

### 3. Checkout Funnel Leakage & Incident RCA
A six-step SQL investigation in BigQuery: pipeline audit, funnel drop-off with window functions, pre-incident baselines, device segmentation, hourly time series pinpointing the deployment, and error-log root cause. Ends with remediation steps and a circuit-breaker alert design.
👉 [Read the case study](https://github.com/Kess1Gflex/ecommerce-funnel-incident-rca)

---

## 🧰 Skills

**Analysis:** SQL (BigQuery) · Python (pandas, NumPy, SciPy, statsmodels) · Excel / Google Sheets
**Methods:** A/B testing · Root cause analysis · Funnel analysis · Scenario simulation · Data cleaning and auditing

---

## 🧭 How I work

1. **Start with the decision.** Define the business question before touching the data.
2. **Audit before analysing.** Check data quality and experiment fairness first.
3. **Rule things out.** Test alternative explanations one at a time.
4. **State the limits.** Every project lists its assumptions next to the recommendation.

---

## 📬 Let’s connect

Open to Business Analyst and Data Analyst roles.

- 💼 [LinkedIn](https://www.linkedin.com/in/ogburogho-blessing-22376b23a)
- ✉️ [ogburoghoblessing@gmail.com](mailto:ogburoghoblessing@gmail.com)
- 🐙 [GitHub](https://github.com/Kess1Gflex)
