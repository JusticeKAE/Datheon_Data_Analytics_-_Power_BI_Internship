# Datheon Data Analytics & Power BI Internship Portfolio

Welcome to my **Datheon Data Analytics & Business Intelligence Internship** repository. This portfolio showcases end-to-end data engineering, star schema modeling, DAX time-intelligence, statistical analysis, and executive dashboard design built with **Power BI Desktop**, **Power Query (`M`)**, **DAX**, and **Excel**.

Each project folder is self-contained and includes its raw source dataset, interactive `.pbix` report, exported PDF report, high-resolution preview image, and detailed technical `README.md`.

---

## Repository Structure

```text
Datheon_Data_Analytics_-_Power_BI_Internship/
├── 02_Superstore_PowerBI_Dashboard/
│   ├── Data/
│   │   └── superstore_sales.csv
│   ├── Superstore_Executive_Dashboard.pbix
│   ├── Superstore_Executive_Dashboard.pdf
│   ├── superstore_executive_dashboard_preview.png
│   └── README.md
├── 03_Telco_Customer_Churn/                     # (Exploratory Churn & Retention Analysis)
│   └── README.md
├── 04_Financial_Variance_Modeling/
│   ├── Data/
│   │   └── financial_sample.xlsx
│   ├── 04_Financial_Variance_Modeling.pbix
│   ├── 04_Financial_Variance_Modeling.pdf
│   ├── 04_Financial_Variance_Modeling.png
│   └── README.md
└── README.md                                    # Overall Internship Portfolio Overview
```

---

## Internship Projects Overview

| Task | Project Title | Core Focus & Tech Stack | Key Business Headline | Links |
| :--- | :--- | :--- | :--- | :---: |
| **Task 02** | **Superstore Executive Sales & Profitability Dashboard** | Power BI Desktop, Power Query (`M`), 4-Table Star Schema, DAX Time Intelligence | **\$2.30M** total sales, **\$286.40K** net profit (`12.47%` margin) across **9,994 orders** (`2015–2018`). Isolated heavy discounting (`>20%`) driving negative margins in `Tables` and `Bookcases`. | [View Folder](./02_Superstore_PowerBI_Dashboard) |
| **Task 03** | **Telco Customer Churn Analysis** | Customer Retention Analytics, Cohort & Segmentation Modeling | Identified primary churn drivers across contract types, tenure cohorts, and monthly billing tiers to support targeted retention strategies. | [View Folder](./03_Telco_Customer_Churn) |
| **Task 04** | **Corporate Financial Performance, Variance & Scenario Modeling** | Power BI Desktop, Income Statement Waterfall, What-If Scenario Sliders, DAX | **\$127.93M** Gross Sales $\rightarrow$ **\$118.73M** Net Sales (`+0.87%` vs. Budget) $\rightarrow$ **\$16.89M** Net Profit (`14.23%` margin). Exposed **`Enterprise`** (`-3.13%` margin) and **U.S.** (`-0.23%` deficit) as priority margin-recovery targets. | [View Folder](./04_Financial_Variance_Modeling) |

---

## Featured Dashboards

### Task 02: Superstore Executive Sales & Profitability Dashboard (`2015–2018`)
* **Architecture:** Normalized 4-table Star Schema (`Fact_Orders`, `Dim_Date`, `Dim_Customer`, `Dim_Product`) with centralized `_Measures`.
* **Key KPIs:** **\$2,297,200.86** Total Sales | **\$286,397.02** Total Profit | **12.47%** Profit Margin | **+20.36%** YoY Growth (`2018`).
* **Top Insight:** Q4 (`September–December`) accounts for **42.89%** of four-year revenue; capping discounts at `20%` on Furniture sub-categories protects overall operating margin.

![Superstore Executive Sales & Profitability Dashboard](02_Superstore_PowerBI_Dashboard/superstore_executive_dashboard_preview.png)

👉 **[Read Full Task 02 Documentation →](./02_Superstore_PowerBI_Dashboard/README.md)**

---

### Task 04: Corporate Financial Performance, Variance & Scenario Modeling (`2013–2014`)
* **Architecture:** Cleaned `financial_sample.xlsx` (`700` rows), engineered a `92%` Gross Sales budget target for realistic variance benchmarking, wired a disconnected `Income_Statement_Steps` waterfall bridge, and built live **`Price Adjustment %`** and **`COGS Adjustment %`** What-If sliders (`-20%` to `+20%`).
* **Key KPIs:** **\$118,726,350** Net Sales | **+0.87% Beat** vs. Budget | **14.23%** Gross Profit % | **85.77%** COGS Ratio.
* **Top Insight:** **Germany** leads pricing discipline (**`+2.52% Beat`**), while the **United States (`-0.23% Deficit`)** misses target due to higher discounting (`8.21%`). **`Enterprise`** is the sole unprofitable segment (**`-3.13%` Segment Margin**; `103.13%` COGS Ratio).

![Corporate Financial Performance, Variance & Scenario Dashboard](04_Financial_Variance_Modeling/04_Financial_Variance_Modeling.png)

👉 **[Read Full Task 04 Documentation →](./04_Financial_Variance_Modeling/README.md)**

---

## Core Technical Skills Demonstrated

* **ETL & Data Hygiene (Power Query `M`):** Removing appended lookup artifacts, trimming malformed headers, imputing missing postal/categorical values, strict data typing, and surrogate/dimension deduplication.
* **Data Modeling:** Star Schema architecture (`1:*` cardinality), dedicated `Dim_Date` tables with chronological sort keys (`Auto date/time` disabled), and disconnected bridge tables for custom waterfall visualizations.
* **Advanced DAX:** Centralized `_Measures` folders, time-intelligence (`SAMEPERIODLASTYEAR`), dynamic conditional formatting (`Beat` / `Deficit` badges, red/green margin alerts), safe division (`DIVIDE`), and floating-point rounding governance (`ROUND`).
* **Executive Dashboard Design:** Clean 16:9 multi-zone layouts, custom tile slicers, KPI scorecards, interactive scenario forecasting sliders, drill-down matrices, and verified totals validated via **DAX Query View**.

---

## How to Explore This Repository

1. **Preview Instantly:** Click any task folder above to inspect the full `README.md`, dashboard preview PNG, and exported PDF report directly in GitHub.
2. **Run Interactively:** Download any `.pbix` file and open it in **Power BI Desktop** to interact with slicers, drill down through hierarchies, and test the What-If scenario sliders.

---

*Portfolio maintained by **Justice KAE** — Datheon Data Analytics & Power BI Internship.*