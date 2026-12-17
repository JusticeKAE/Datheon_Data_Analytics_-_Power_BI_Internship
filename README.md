# Datheon Data Analytics & Power BI Internship Portfolio

Welcome to my **Datheon Data Analytics & Business Intelligence Internship** repository. This portfolio brings together four end-to-end analytics projects covering **Python Exploratory Data Analysis (EDA)**, **Star Schema data modeling**, **DAX time intelligence**, **customer churn & cohort retention modeling**, and **corporate financial variance & scenario forecasting**.

Each task folder is self-contained with its raw dataset, source notebooks/Power BI `.pbix` reports, exported PDF deliverables, high-resolution visual previews, and full technical documentation.

---

## Repository Structure

```text
Datheon_Data_Analytics_-_Power_BI_Internship/
├── 01_Superstore_Python_EDA/
│   ├── Data/
│   │   └── superstore_sales.csv
│   ├── 01_Superstore_Python_EDA.ipynb
│   ├── 01_monthly_sales_velocity.png
│   ├── 02_discount_vs_profit.png
│   ├── 03_category_region_performance.png
│   └── Task 1 README - Superstore Python EDA.md
├── 02_Superstore_PowerBI_Dashboard/
│   ├── Data/
│   │   └── superstore_sales.csv
│   ├── Superstore_Executive_Dashboard.pbix
│   ├── Superstore_Executive_Dashboard.pdf
│   ├── superstore_executive_dashboard_preview.png
│   └── README.md
├── 03_Telco_Customer_Churn/
│   ├── Data/
│   │   └── telco_customer_churn.csv
│   ├── 03_Telco_Churn_Analysis.ipynb
│   ├── 03_Telco_Churn_Analysis.pbix
│   ├── 03_Telco_Churn_Analysis.pdf
│   ├── churn_risk_drivers.png
│   ├── cohort_retention_heatmap.png
│   ├── retention_curves.png
│   ├── telco_dashboard_preview.png
│   └── README.md
├── 04_Financial_Variance_Modeling/
│   ├── Data/
│   │   └── financial_sample.xlsx
│   ├── 04_Financial_Variance_Modeling.pbix
│   ├── 04_Financial_Variance_Modeling.pdf
│   ├── 04_Financial_Variance_Modeling.png
│   └── README.md
└── README.md
```

---

## Internship Projects Summary

| Task | Project Title | Tech Stack | Headline Business Finding | Folder Link |
| :--- | :--- | :--- | :--- | :---: |
| **Task 01** | **Superstore Retail Sales & Profitability EDA** | Python 3, Pandas, NumPy, Matplotlib, Seaborn, Jupyter | **\$2.30M** sales, **\$286.40K** profit (`12.47%` margin) across **9,994 orders**. Discounts **`>20%`** collapse margins to **`-15.30%`**; `Tables` and `Bookcases` lose money due to steep markdowns. | [View Folder](./01_Superstore_Python_EDA) |
| **Task 02** | **Superstore Executive Sales & Profitability Dashboard** | Power BI Desktop, Power Query (`M`), 4-Table Star Schema, DAX | **+20.36%** YoY sales growth (`2018`), Q4 (`Sep–Dec`) drives **42.89%** of revenue; conditional matrix isolates negative-margin sub-categories. | [View Folder](./02_Superstore_PowerBI_Dashboard) |
| **Task 03** | **Telecom Customer Churn & Cohort Retention Analysis** | Python, Scikit-Learn, Seaborn, Power BI Desktop, DAX | **26.54%** overall churn (**\$139.1K/mo** MRR lost). Ultra high-risk (`M2M` + `Fiber Optic` + `No Tech Support`) churns at **57.52%**. | [View Folder](./03_Telco_Customer_Churn) |
| **Task 04** | **Corporate Financial Performance, Variance & Scenario Modeling** | Power BI Desktop, Power Query (`M`), Waterfall Bridge, What-If Sliders, DAX | **\$118.73M** Net Sales (**+0.87% Beat** vs. Budget), **\$16.89M** Net Profit (`14.23%` margin). **`Enterprise`** (`-3.13%` margin) and **U.S.** (`-0.23%` deficit) flagged for margin recovery. | [View Folder](./04_Financial_Variance_Modeling) |

---

## Featured Project Previews

### Task 01: Superstore Retail Sales & Profitability EDA (Python)
Cleaned **806 appended metadata rows**, imputed **11 missing postal codes** (`05401`), engineered temporal/discount-tier features, and quantified the commercial impact of discount erosion across **\$2,297,200.86** in revenue (`2015–2018`).

![Task 01 - Monthly Sales Velocity](01_Superstore_Python_EDA/01_monthly_sales_velocity.png)

👉 [**Read Full Task 01 Documentation →**](./01_Superstore_Python_EDA/Task%201%20README%20-%20Superstore%20Python%20EDA.md)

---

### Task 02: Superstore Executive Sales & Profitability Dashboard (Power BI)
Normalized **4-table Star Schema** (`Fact_Orders`, `Dim_Date`, `Dim_Customer`, `Dim_Product`) with centralized **`_Measures`**, YoY time-intelligence KPIs, Q4 seasonality combo trends, and conditional margin formatting.

![Task 02 - Superstore Executive Dashboard](02_Superstore_PowerBI_Dashboard/superstore_executive_dashboard_preview.png)

👉 [**Read Full Task 02 Documentation →**](./02_Superstore_PowerBI_Dashboard/README.md)

---

### Task 03: Telecom Customer Churn & Cohort Retention Analysis (Python & Power BI)
Analyzed **7,043 IBM Telco subscribers** (`1,869` churned; **\$1.67M** annualized MRR loss) combining Logistic Regression churn probability scoring and cohort retention heatmaps in Python with an interactive 5-zone Power BI dashboard.

![Task 03 - Telco Customer Churn & Cohort Retention Dashboard](03_Telco_Churn_Cohort_Analysis/telco_dashboard_preview.png)

👉 [**Read Full Task 03 Documentation →**](./03_Telco_Churn_Cohort_Analysis/README.md)

---

### Task 04: Corporate Financial Performance, Variance & Scenario Modeling (Power BI)
Modeled **700 corporate financial records** (`Sept 2013 – Dec 2014`) featuring a `92%` Gross Sales budget target for **Beat / Deficit** variance tracking, an **Income Statement Revenue Erosion Waterfall**, and live **`Price Adjustment %`** & **`COGS Adjustment %`** What-If sliders (`-20%` to `+20%`).

![Task 04 - Corporate Financial Performance, Variance & Scenario Dashboard](04_Financial_Variance_Modeling/04_Financial_Variance_Modeling.png)

👉 [**Read Full Task 04 Documentation →**](./04_Financial_Variance_Modeling/README.md)

---

## Core Technical Skills Demonstrated

- **Python Data Analysis & Visualization:** Pandas & NumPy ETL pipelines, missing value imputation, cohort engineering, Scikit-Learn churn probability scoring, and 300 DPI Matplotlib/Seaborn statistical visuals.
- **Power Query (`M`) & Data Hygiene:** Removing appended lookup rows, trimming hidden header whitespace (`' Sales'`), replacing null bands, strict numeric/date typing, and dimension deduplication.
- **Data Modeling:** Star Schema architecture (`1:*` cardinality), dedicated `Dim_Date` tables with chronological sort keys (`Auto date/time` disabled), and disconnected bridge tables for waterfall charts.
- **Advanced DAX & Scenario Modeling:** Centralized `_Measures` groups, time intelligence (`SAMEPERIODLASTYEAR`), dynamic conditional badges (`Beat` / `Deficit`), safe division (`DIVIDE`), and interactive What-If numeric range parameters.
- **Executive Dashboard Design:** 16:9 multi-zone layouts, tile slicers, KPI scorecards, drill-down matrices, and benchmark validation via **DAX Query View**.

---

## How to Explore This Repository

1. **Browse on GitHub:** Click any task folder above to view full technical documentation, embedded charts, and exported PDF reports.
2. **Run Locally:** Open `.ipynb` notebooks in Jupyter / VS Code (`Restart & Run All`) or open `.pbix` files in **Power BI Desktop** to interact with slicers, drill-downs, and scenario sliders.

*Portfolio maintained by **Justice KAE** — Datheon Data Analytics & Power BI Internship.*
