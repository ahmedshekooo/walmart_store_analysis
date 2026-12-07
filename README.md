<!-- <i class="fa-solid fa-basket-shopping"></i> -->
# Walmart Retail Sales Analysis & Dashboard

![Walmart Analysis Dashboard](Walmart%20Analysis%20Dashboard.jpg)

## Overview

An end-to-end exploratory data analysis (EDA) and business intelligence dashboard project built in **Google Sheets** examining historical weekly sales performance across **45 Walmart retail stores** from **February 5, 2010, to October 26, 2012** (143 weeks; 6,435 store-week observations). The project evaluates store-level revenue distribution, holiday demand lift, seasonal trends, year-over-year (YoY) performance, and sensitivity to external macroeconomic and weather variables.

---

## Project Assets & Structure

```text
├── Walmart Data.csv                 # Raw historical retail dataset (6,435 records × 8 fields)
├── Walmart Data Analysis (Sheets)   # Google Sheets workbook with cleaned data, pivot tables, and dashboard (exported as .xlsx)
├── Walmart Analysis Dashboard.jpg   # High-resolution visual export of the executive KPI dashboard
└── README.md                        # Project documentation, methodology, and key findings
```

### Google Sheets Workbook Breakdown (`Walmart Data Analysis`)
The analytical Google Sheets workbook is organized into seven structured tabs:
1. **`Walmart Data Analysis and Forca`**: Cleaned master dataset with standardized date formats and boolean holiday flags.
2. **`Average Weekly Sales by Year`**: Annual sales aggregation comparing 2010, 2011, and 2012 average weekly revenue.
3. **`Sum of Weekly_Sales by Date`**: Chain-wide weekly revenue time series across all 143 reporting weeks.
4. **`AVERAGE of Weekly_Sales by Mont`**: Monthly seasonality breakdown highlighting Q4 holiday spikes and Q1 post-holiday troughs.
5. **`AVERAGE of Weekly_Sales vs. Hol`**: Comparative analysis of holiday weeks (`TRUE`) versus regular operating weeks (`FALSE`).
6. **`AVERAGE of Weekly_Sales vs. Sto`**: Store-by-store performance ranking identifying top-performing and underperforming locations.
7. **`Dashboard`**: Executive visual summary combining Google Sheets scorecard charts, bar charts, time-series line charts, and scatter plots.

---

## Dataset Schema (`Walmart Data.csv`)

| Column Name | Data Type | Description |
| :--- | :--- | :--- |
| `Store` | Integer | Unique store identifier (`1` through `45`) |
| `Date` | Date (`DD-MM-YYYY`) | Week-ending reporting date (`05-02-2010` to `26-10-2012`) |
| `Weekly_Sales` | Float (USD) | Total gross weekly revenue recorded for the given store |
| `Holiday_Flag` | Binary (`0` / `1`) | Indicates whether the week includes a major US holiday (`1` = Holiday week, `0` = Regular week) |
| `Temperature` | Float (°F) | Average regional air temperature during the reporting week |
| `Fuel_Price` | Float (USD/gal) | Regional retail cost of fuel per gallon |
| `CPI` | Float | Prevailing regional Consumer Price Index |
| `Unemployment` | Float (%) | Prevailing regional unemployment rate |

*Major holidays captured by `Holiday_Flag = 1` correspond to Super Bowl, Labor Day, Thanksgiving, and Christmas weeks.*

---

## Key Analytical Findings

### 1. Executive KPIs & Year-over-Year (YoY) Performance
* **Total Cumulative Revenue:** **$6.74 Billion** (`$6,737,218,987.11`) across all 45 stores over 143 weeks.
* **Overall Average Weekly Sales:** **$1.05 Million** (`$1,046,964.88`) per store per week.
* **Annual Performance Comparison:**
  * **2010:** `$1,059,669.50` average weekly sales
  * **2011:** `$1,046,239.32` average weekly sales (`-1.27%` vs. 2010)
  * **2012 (through Oct 26):** `$1,033,660.39` average weekly sales (**`-1.2%`** vs. 2011, noting that 2012 records exclude peak November–December holiday weeks)

### 2. Store-Level Performance Dispersion
Revenue varies by more than **8x** between the highest- and lowest-volume locations:

| Rank Tier | Store ID | Average Weekly Sales |
| :--- | :---: | :---: |
| **Top 1** | **Store 20** | `$2,107,676.87` |
| **Top 2** | **Store 4** | `$2,094,712.96` |
| **Top 3** | **Store 14** | `$2,020,978.40` |
| **Top 4** | **Store 13** | `$2,003,620.31` |
| **Top 5** | **Store 2** | `$1,925,751.34` |
| **Bottom 5** | **Store 38** | `$385,731.65` |
| **Bottom 4** | **Store 36** | `$373,511.99` |
| **Bottom 3** | **Store 5** | `$318,011.81` |
| **Bottom 2** | **Store 44** | `$302,748.87` |
| **Bottom 1** | **Store 33** | `$259,861.69` |

### 3. Holiday Lift & Seasonality
* **Holiday Week Lift:** Holiday weeks generate an average of **`$1,122,887.89`** per store compared to **`$1,041,256.38`** during non-holiday weeks—representing a **`+7.84%` revenue uplift**.
* **Monthly Seasonality:**
  * **Peak Month:** **December** leads all months with **`$1,281,863.63`** in average weekly sales (`+22.4%` above the overall mean), followed by **November** at **`$1,147,265.90`**.
  * **Lowest Month:** **January** records the lowest post-holiday volume at **`$923,884.55`** (`-11.8%` below the overall mean).
  * **Time-Series Spikes:** Chain-wide weekly revenue consistently surges above **`$75M–$80M/week`** during late November (Black Friday/Thanksgiving) and late December (Christmas).

### 4. External & Macroeconomic Sensitivity
Correlation analysis across all 6,435 records shows weak linear sensitivity between weekly store sales and external regional indicators:
* **Unemployment (`r = -0.1062`):** Slight negative correlation; higher local unemployment modestly dampens discretionary retail spending.
* **Consumer Price Index (`r = -0.0726`):** Weak negative relationship with weekly sales volume.
* **Temperature (`r = -0.0638`):** Minimal direct linear impact, though mild-to-cool weather (`40°F–75°F`) aligns with peak Q4 shopping periods.
* **Fuel Price (`r = +0.0095`):** Virtually no linear correlation with weekly store sales.

---

## Dashboard Visual Components (`Walmart Analysis Dashboard.jpg`)

1. **Google Sheets Scorecard Charts:** Highlights overall Average Weekly Sales (`$1.05M`) and 2012 vs. 2011 Average Weekly Sales (`$1.03M`, `-1.2%`).
2. **Top 5 Stores Column Chart:** Compares average weekly revenue for Stores `20`, `4`, `14`, `13`, and `2`.
3. **Bottom 5 Stores Column Chart:** Compares average weekly revenue for Stores `38`, `36`, `5`, `44`, and `33`.
4. **Holiday vs. Non-Holiday Column Chart:** Contrasts average weekly sales for `Holiday_Flag = TRUE` vs. `FALSE`.
5. **Monthly Seasonality Chart with Trendline:** Displays average weekly sales across January–December with an upward Q4 trendline.
6. **Weekly Sales Time-Series Line Chart:** Tracks aggregate chain-wide `SUM(Weekly_Sales)` from 2010 to 2012, isolating recurring Q4 peaks.
7. **Weekly Sales vs. Temperature Scatter Chart:** Visualizes sales density across regional temperature ranges (`0°F–100°F`).

---

## Strategic Recommendations

* **Inventory & Staffing Optimization for Q4:** Increase inventory allocation and seasonal staffing ahead of November and December—particularly at high-volume flagship stores (`20`, `4`, `14`, `13`, `2`)—to capture the `+7.8%` holiday lift and `+22%` December surge without stockouts.
* **January Retention Promotions:** Counteract the steep January post-holiday dip (`$923.9K` average) with targeted clearance events, gift-card redemption campaigns, and essential-goods bundles.
* **Store-Tier Benchmarking:** Investigate operational, square-footage, and demographic differences between top-tier stores (`>$2.0M/week`) and bottom-tier locations (`<$390K/week`) to tailor assortment sizing and local marketing budgets.

---

## How to Use

1. **Explore Raw Data:** Import `Walmart Data.csv` into Google Sheets, Python (`pandas`), R, or SQL to run custom regressions or time-series forecasting models.
2. **Inspect Pivot Tables & Charts:** Open the workbook in **Google Sheets** (or via the exported `.xlsx` file) to review underlying pivot tables, scorecard configurations, and dynamic chart ranges.
3. **Share Executive Summary:** Embed `Walmart Analysis Dashboard.jpg` in presentations or stakeholder reports for a single-page visual overview.
