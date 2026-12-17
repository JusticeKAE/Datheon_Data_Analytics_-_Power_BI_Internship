# Task 4: Corporate Financial Performance, Variance & Scenario Modeling (Power BI)

## 1. Executive Overview

An executive-grade financial telemetry and scenario forecasting dashboard built in **Power BI Desktop**, modeling **700 corporate financial records** (`September 2013 – December 2014`) from the Microsoft Financial Sample dataset across **$127.93M in Gross Sales**, **$118.73M in Net Sales**, and **$16.89M in Net Profit**.

Featuring a normalized Star Schema (`Financials` + `Dim_Date` + disconnected `Income_Statement_Steps` bridge), dynamic **Actual vs. Budget variance badges**, a **Revenue Erosion Waterfall**, and interactive **What-If scenario sliders**, this report enables finance leaders to diagnose discount erosion, isolate unprofitable segments, and simulate margin sensitivity in real time.

![Corporate Financial Performance, Variance & Scenario Dashboard](04_Financial_Variance_Modeling.png)

## 2. Folder Structure & Deliverables

```
04_Financial_Variance_Modeling/
├── Data/
│   └── financial_sample.xlsx                    # Source dataset (700 rows, 16 raw columns)
├── 04_Financial_Variance_Modeling.pbix          # Interactive Power BI report, Star Schema & DAX model
├── 04_Financial_Variance_Modeling.pdf           # High-resolution exported executive PDF report
├── 04_Financial_Variance_Modeling.png           # Full-canvas dashboard preview image
└── README.md                                    # Project documentation, benchmarks & DAX reference

```

## 3. Verified Financial Benchmarks (`Sept 2013 – Dec 2014`)

All DAX measures were validated against raw transactional totals inside Power BI's **DAX Query View**:

| Dimension / Filter | Net Sales | Budget Sales (`92% Gross`) | Variance % | COGS Ratio | Segment Margin | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| **All Rows (`700` records)** | **$118,726,350.26** | **$117,697,070.62** | **+0.87% Beat** | **85.77%** | **14.23%** | 
| **Government** | $52,504,260.67 | $51,890,821.18 | +1.18% Beat | 78.31% | **21.69%** | 
| **Small Business** | $42,427,918.50 | $42,266,364.00 | +0.38% Beat | 90.23% | **9.77%** | 
| **Enterprise** | $19,611,694.38 | $19,383,480.00 | +1.18% Beat | 103.13% | **-3.13%** | 
| **Midmarket** | $2,381,883.08 | $2,376,056.40 | +0.25% Beat | 72.29% | **27.71%** | 
| **Channel Partners** | $1,800,593.64 | $1,780,349.04 | +1.14% Beat | 26.87% | **73.13%** | 
| **Germany** | $23,505,340.82 | $22,927,750.10 | **+2.52% Beat** | 84.34% | 15.66% | 
| **United States of America** | $25,029,830.16 | $25,087,809.36 | **-0.23% Deficit** | 88.03% | 11.97% | 

## 4. Data Engineering & Star Schema Architecture

### Power Query (`M`) Data Cleaning

* **Column Header Hygiene:** Removed the hidden leading space on `' Sales'` (`" Sales"` $\rightarrow$ `"Sales"`) to ensure clean DAX referencing.

* **Null Imputation:** Replaced `53` `null` values in `Discount Band` (where zero-discount rows were parsed as blank by Excel) with `"None"`.

* **Budget Target Engineering:** Added **`Budget Sales`** using `Number.Round([Gross Sales] * 0.92, 2)` (typed explicitly as **Decimal Number**) to model an **8% maximum discount allowance** against the dataset's actual `7.20%` average discount rate—producing realistic **Beat (`+`)** and **Deficit (`-`)** variances across regions.

### Star Schema & Disconnected Bridge Tables

* **`Financials` (`700` rows):** Fact table containing geographic segments, products, manufacturing unit prices (`$3–$260`), and P&L telemetry.

* **`Dim_Date` (`2013-09-01` to `2014-12-31`):** Marked as the official Date Table (`Auto date/time` disabled) with `1:*` relationship to `Financials[Date]`.

* **`Income_Statement_Steps` (Disconnected):** Drives the Income Statement Waterfall erosion sequence (`Gross Sales` $\rightarrow$ `Discounts` $\rightarrow$ `Net Sales` $\rightarrow$ `COGS` $\rightarrow$ `Net Profit`).

* **What-If Parameters:** Numeric range parameters **`Price Adjustment %`** (`-20%` to `+20%`) and **`COGS Adjustment %`** (`-20%` to `+20%`) powering live margin simulation.

## 5. Core DAX Measures (`_Measures`)

```dax
// Core Income Statement Telemetry
Gross Sales = SUM ( Financials[Gross Sales] )
Total Discounts = SUM ( Financials[Discounts] )
Net Sales = SUM ( Financials[Sales] )
Total COGS = SUM ( Financials[COGS] )
Net Profit = SUM ( Financials[Profit] )

// Financial Telemetry Ratios
Gross Profit % = DIVIDE ( [Net Sales] - [Total COGS], [Net Sales], 0 )
COGS Ratio = DIVIDE ( [Total COGS], [Net Sales], 0 )
Segment Margin = DIVIDE ( [Net Profit], [Net Sales], 0 )

// Actual vs. Budget Variance & Badges
Budget Sales = SUM ( Financials[Budget Sales] )
Sales Variance ($) = [Net Sales] - [Budget Sales]
Sales Variance % = DIVIDE ( [Sales Variance ($)], [Budget Sales], 0 )

Variance Badge = 
VAR VarPct = [Sales Variance %]
RETURN
IF (
    ISBLANK ( VarPct ),
    BLANK (),
    IF (
        VarPct >= 0,
        FORMAT ( VarPct, "+0.00%" ) & " Beat",
        FORMAT ( VarPct, "+0.00%;-0.00%;0.00%" ) & " Deficit"
    )
)

Badge Text Color = IF ( [Sales Variance %] >= 0, "#15803D", "#B91C1C" )
Badge Fill Color = IF ( [Sales Variance %] >= 0, "#DCFCE7", "#FEE2E2" )

// Dynamic What-If Scenario Forecasting
Forecasted Net Sales = [Net Sales] * ( 1 + 'Price Adjustment %'[Price Adjustment % Value] )
Forecasted COGS = [Total COGS] * ( 1 + 'COGS Adjustment %'[COGS Adjustment % Value] )
Forecasted Profit = [Forecasted Net Sales] - [Forecasted COGS]
Scenario Profit Delta ($) = ROUND ( [Forecasted Profit] - [Net Profit], 2 )
```

## 6. Dashboard Visual Zones & Key Insights

1. **Filters & Scenario Simulation (Top-Left):** Tile slicers for `Year` and `Country`, paired with live **`Price Adjustment %`** and **`COGS Adjustment %`** sliders.

2. **Executive KPI Strip (Top-Right):** 6 scorecards displaying `Net Sales` (`$118,726,350`), `Sales Variance %` (`+0.87%`), `Gross Profit %` (`14.23%`), `COGS Ratio` (`85.77%`), `Forecasted Profit` (`$16,893,702`), and `Scenario Profit Delta ($)` (`$0` baseline).

3. **Income Statement Revenue Erosion Waterfall (Middle-Left):** Steps from **`$127.9M` Gross Sales** down by **`-$9.2M` Discounts** and **`-$101.8M` COGS** to arrive at **`$16.9M` Net Profit**.

4. **Net Sales vs. Budget Sales by Country (Middle-Right):** Clustered bar chart paired with conditional **`Beat` / `Deficit`** variance badges—highlighting strong discount discipline in **Germany (`+2.52% Beat`)** vs. target shortfalls in the **United States (`-0.23% Deficit`)**.

5. **Segment, Product & Cost Center P&L Matrix (Bottom):** Expandable hierarchy (`Segment` $\rightarrow$ `Product` $\rightarrow$ `Manufacturing Price`) exposing **`Enterprise`** as the sole loss-making segment (**`103.13%` COGS Ratio**, **`-3.13%` Segment Margin**) where manufacturing cost exceeds net realized price.

## 7. Strategic Recommendations

* **Reprice or Restructure `Enterprise` Contracts:** Because `Enterprise` COGS exceeds Net Sales by `3.13%`, leadership should enforce price floors or reduce discount tiers on high-cost manufacturing lines.

* **Replicate Germany's Discount Discipline in the U.S.:** Lowering average U.S. discounting from `8.21%` to Germany's `5.68%` level would eliminate the U.S. budget deficit and add significant bottom-line profit without requiring higher unit volume.