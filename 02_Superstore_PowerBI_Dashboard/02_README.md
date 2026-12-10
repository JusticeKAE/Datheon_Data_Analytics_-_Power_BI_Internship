# Task 2: Superstore Executive Sales & Profitability Dashboard (Power BI)

## 1. Executive Overview
An end-to-end interactive business intelligence report developed in **Power BI Desktop (`v22.160.1151.0`)** analyzing four years of U.S. retail operations (`2015–2018`) across **9,994 validated orders**, **$2.30M in gross revenue**, and **$286.40K in net profit**. 

Engineered on a normalized **4-table Star Schema** with custom **DAX** time-intelligence measures and dynamic conditional formatting, this single-screen executive dashboard enables C-suite stakeholders to monitor top-line revenue velocity, diagnose margin erosion across product sub-categories, and slice performance dynamically by fiscal year and geographic region.

![Superstore Executive Sales & Profitability Dashboard](superstore_executive_dashboard_preview.png)

---

## 2. Folder Structure & Deliverables

```text
02_Superstore_PowerBI_Dashboard/
├── Data/
│   └── superstore_sales.csv                     # Raw retail dataset (cleaned via Power Query M)
├── Superstore_Executive_Dashboard.pbix          # Interactive Power BI Desktop report & Star Schema model
├── Superstore_Executive_Dashboard.pdf           # High-resolution exported executive PDF report
├── superstore_executive_dashboard_preview.png   # Full-canvas preview image for documentation
└── README.md                                    # Project documentation, schema & DAX reference
```

---

## 3. Verified Annual Performance Benchmarks (`2015–2018`)
All DAX measures were validated against raw transactional benchmarks using Power BI's **DAX Query View**:

| Period Filter | Total Sales | Total Profit | Profit Margin % | Total Orders | YoY Sales Growth % |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **All Years (2015–2018)** | **$2,297,200.86** | **$286,397.02** | **12.47%** | **5,009** | *(All-Period View)* |
| **2015** | $484,247.50 | $49,543.97 | 10.23% | 969 | *(Baseline Year)* |
| **2016** | $470,532.51 | $61,618.60 | 13.10% | 1,038 | -2.83% |
| **2017** | $609,205.60 | $81,795.17 | 13.43% | 1,315 | +29.47% |
| **2018** | $733,215.26 | $93,439.27 | 12.74% | 1,687 | +20.36% |

---

## 4. ETL Pipeline & Star Schema Architecture

### Power Query (`M`) Data Cleaning & Transformation
- **Schema Anomaly Resolution:** Filtered out `806` appended lookup rows (`People` and `Returns` metadata tables) at the bottom of `Data/superstore_sales.csv` where `Order Date` and `Sales` were null, isolating the exact `9,994` valid transaction records.
- **Geographic Standardization:** Imputed `11` missing postal codes for Burlington, Vermont (`05401`) and enforced `Text` data typing on `Postal Code` to preserve leading zeros across East Coast states.
- **Dimension Deduplication:** Deduplicated `Dim_Product` strictly on `Product ID` (`1,862` unique SKUs) to resolve `32` duplicate product naming variants and guarantee clean one-to-many (`1:*`) relationships.

### 4-Table Star Schema + Dedicated `_Measures` Group
- **`Fact_Orders` (`9,994` rows):** Central fact table storing foreign keys (`Order Date`, `Customer ID`, `Product ID`), shipping attributes (`Ship Mode`, `Region`, `State`, `City`), and core financial metrics (`Sales`, `Quantity`, `Discount`, `Profit`).
- **`Dim_Date` (`1,461` days, `2015–2018`):** Generated via DAX `CALENDAR()` with chronological sort keys (`Month Number`, `Year-Month Sort`), explicitly marked as the official Date Table with `Auto date/time` disabled.
- **`Dim_Customer` (`793` unique customers):** Customer demographics and market segments (`Consumer`, `Corporate`, `Home Office`).
- **`Dim_Product` (`1,862` unique products):** 3-level product hierarchy (`Category` $\rightarrow$ `Sub-Category` $\rightarrow$ `Product Name`).

---

## 5. Core DAX Measures (`_Measures`)

All KPIs are centralized inside a dedicated **`_Measures`** calculation group for clean model governance:

```dax
// Core Volume & Revenue Metrics
Total Sales = SUM ( Fact_Orders[Sales] )

Total Profit = SUM ( Fact_Orders[Profit] )

Total Orders = DISTINCTCOUNT ( Fact_Orders[Order ID] )

Total Quantity = SUM ( Fact_Orders[Quantity] )

// Profitability & Discount Ratios
Profit Margin % = DIVIDE ( [Total Profit], [Total Sales], 0 )

Avg Discount % = AVERAGE ( Fact_Orders[Discount] )

// Time-Intelligence Growth Measures
Prior Year Sales = CALCULATE ( [Total Sales], SAMEPERIODLASTYEAR ( Dim_Date[Date] ) )

YoY Sales Growth % = DIVIDE ( [Total Sales] - [Prior Year Sales], [Prior Year Sales], BLANK () )

// Conditional Formatting Rule
Margin Color = IF ( [Profit Margin %] < 0, "#C0392B", "#1E8449" )
```

---

## 6. Dashboard Layout & Key Business Insights

1. **Top-Left Slicer Bar (`Year` & `Region`):** Styled as custom navy tile buttons (`#1B365D`) enabling instant cross-filtering across `2015–2018` and all four U.S. regions (`West`, `East`, `Central`, `South`).
2. **Top-Right KPI Strip (5 Scorecards):** Displays exact figures (`Display units: None`) for `Total Sales`, `Total Profit`, `Profit Margin %`, `Total Orders`, and dynamic `YoY Sales Growth %`.
3. **Middle-Left Combo Trend (`Sales & Profit by Year-Month`):** Line and clustered column chart revealing strong Q4 seasonality (`September–December` generates **42.89%** of total four-year revenue) alongside steady post-2016 top-line expansion (**+29.47%** in 2017; **+20.36%** in 2018).
4. **Middle-Right Hierarchy (`Category & Sub-Category Treemap`):** Sized by `Total Sales` and color-saturated by `Profit Margin %`—contrasting high-margin leaders (**Copiers** and **Paper** in deep green) against unprofitable sub-categories (**Tables** and **Bookcases** in red).
5. **Bottom Full-Width (`Performance Matrix`):** Expandable `Category` $\rightarrow$ `Sub-Category` matrix displaying `Total Sales`, `Total Profit`, `Profit Margin %`, `Avg Discount %`, and `Total Orders` with conditional cell highlighting (`[Margin Color]`), proving that heavy discounting (`>20%` average discount on Tables, Bookcases, and Supplies) directly drives negative operating margins.

---

## 7. Strategic Recommendations
- **Cap Promotional Discounting at 20%:** Establish automated approval thresholds on Furniture (`Tables` and `Bookcases`) where unchecked discounts erode gross margin into net losses.
- **Scale High-Margin Technology & Office Lines:** Reallocate Q4 promotional spend toward high-margin sub-categories (`Copiers`, `Phones`, `Accessories`, and `Paper`) to maximize net profit conversion during peak holiday demand.
