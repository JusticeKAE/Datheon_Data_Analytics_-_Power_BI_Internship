# Task 3: Telecom Customer Churn & Cohort Retention Analysis

## Executive Overview
An end-to-end customer retention and churn risk investigation of **7,043 IBM Telco subscribers** combining **Python (Pandas, Scikit-Learn, Seaborn)** for cohort engineering and churn probability scoring with an interactive **Power BI Desktop** executive dashboard.

![Telco Customer Churn & Cohort Retention Dashboard](telco_dashboard_preview.png)

---

## Key Metrics & Verified Benchmarks

| Metric / Segment | Customers | Churned | Churn Rate % | Retention Rate % |
| :--- | :---: | :---: | :---: | :---: |
| **Overall Subscriber Baseline** | **7,043** | **1,869** | **26.54%** | **73.46%** |
| **0–12 Months Tenure Cohort** | 2,186 | 1,037 | **47.44%** | **52.56%** |
| **61–72 Months Tenure Cohort** | 1,407 | 93 | **6.61%** | **93.39%** |
| **Month-to-Month Contract** | 3,875 | 1,655 | **42.71%** | **57.29%** |
| **One-Year Contract** | 1,473 | 166 | **11.27%** | **88.73%** |
| **Two-Year Contract** | 1,695 | 48 | **2.83%** | **97.17%** |
| **Fiber Optic (No Tech Support)** | 2,230 | 1,101 | **49.37%** | **50.63%** |
| **Electronic Check Payment** | 2,365 | 1,071 | **45.29%** | **54.71%** |
| **Ultra High-Risk (`M2M` + `Fiber` + `No TechSupport`)** | **1,796** | **1,033** | **57.52%** | **42.48%** |

- **Monthly Recurring Revenue (MRR) Lost to Churn:** **$139,130.85 / month** ($1.67M annualized).

---

## Cohort Retention & Churn Risk Visuals

### Cohort Retention Heatmap & Lifecycle Curves
| Cohort Retention Matrix | Retention Curves by Contract Vintage |
| :---: | :---: |
| ![Cohort Heatmap](cohort_retention_heatmap.png) | ![Retention Curves](retention_curves.png) |

### High-Risk Service & Payment Drivers
![Churn Risk Drivers](churn_risk_drivers.png)

---

## Strategic Retention Recommendations
1. **First-Year Contract Migration Offer:** First-year Month-to-Month subscribers retain at just **48.65%** (vs. **89.52%** on 1-Year and **100.00%** on 2-Year plans). Introduce a targeted Month-3 loyalty discount (10–15% bill credit) to convert Month-to-Month accounts into 1-Year contracts.
2. **Bundle Complimentary Tech Support with Fiber Optic:** Unprotected Fiber Optic users churn at **49.37%**—and **57.52%** on Month-to-Month contracts (accounting for **55.3% of all company churn**). Bundling 6 months of free Tech Support directly reduces technical attrition.
3. **Auto-Pay Billing Incentive:** Electronic check payers churn at **45.29%**, nearly triple automatic credit card (**15.24%**) and bank transfer (**16.71%**) subscribers. Offer a **$5/month auto-pay credit** to transition manual check payers to automated billing.

---

## Deliverables Included
- [`telco_churn_analysis.ipynb`](telco_churn_analysis.ipynb) — Data quality audit, tenure cohort engineering, Logistic Regression churn probability scoring, and 300 DPI visual exports.
- [`Telco_Churn_Retention_Dashboard.pbix`](Telco_Churn_Retention_Dashboard.pbix) — Interactive 5-zone Power BI dashboard with custom DAX measures and conditional retention heatmap.
- [`Telco_Churn_Report.pdf`](Telco_Churn_Report.pdf) — Exported executive PDF report.
