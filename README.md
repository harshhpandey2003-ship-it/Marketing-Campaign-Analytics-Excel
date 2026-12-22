# Marketing Campaign Performance Analytics & Budget Simulator (MS Excel)

An end-to-end marketing analytics workflow, interactive executive dashboard, and budget reallocation simulator built in **MS Excel** covering **973 cleaned campaign logs** (from 1,030 raw records) across **15 campaigns** and **6 marketing channels** (Jan–Nov 2026).

---

## Executive Dashboard

![Marketing Campaign Performance & ROAS Dashboard](Dashboard.png)

---

## Key Portfolio Metrics (Jan–Nov 2026)

| Metric | Value | Calculation / Methodology |
| :--- | :---: | :--- |
| **Total Net Spend** | ₹2,69,61,983 (₹2.70 Cr) | `Ad_Spend × (1 + Agency_Fee_Pct)` |
| **Attributed Revenue** | ₹9,31,38,182 (₹9.31 Cr) | Sum of cleaned attributed revenue logs |
| **Blended Net Profit** | ₹6,61,76,199 (₹6.62 Cr) | `Attributed_Revenue − Net_Spend` (Pivot Calculated Field) |
| **Blended ROAS** | 3.45x | `SUM(Attributed_Revenue) / SUM(Net_Spend)` |
| **Click-Through Rate (CTR)** | 3.08% | `SUM(Clicks) / SUM(Impressions)` |
| **Cost Per Lead (CPL)** | ₹49.22 | `SUM(Net_Spend) / SUM(Leads)` *(rounded to ₹49 on KPI card)* |
| **Cost Per Conversion (CAC)** | ₹152.44 | `SUM(Net_Spend) / SUM(Conversions)` |

---

## What-If Budget Simulator & Dec 2026 Forecast

![What-If Budget Simulator & December Forecast](Simulator.png)

* **Near Budget-Neutral Reallocation:** Shifting spend within ±25% guardrails (**+25%** Email & WhatsApp CRM, **+20%** Amazon Sponsored Brands, **+5%** Google Search & Shopping; trimming **-10%** Meta Ads, **-15%** LinkedIn, **-10%** YouTube) projects **+₹41,02,727 (+4.4%)** in incremental revenue and **+₹40,70,954** in net profit lift, raising Blended ROAS from **3.45x to 3.60x** at practically identical spend (+₹31,773). *(Assumes constant historical ROAS; scaling above ~25–30% in live campaigns typically faces diminishing returns.)*
* **Partial-Month Forecast Adjustment:** Because November logs end on 22 Nov 2026 (`₹64,74,579` partial month), running `FORECAST.LINEAR` across all 11 months artificially pulls December down to `₹82,07,574`. Restricting the regression to the **10 complete months (Jan–Oct)** delivers a cleaner **₹91,53,105** December 2026 baseline.

---

## Technical & Analytical Highlights

1. **Power Query ETL & Data Hygiene:** Cleaned 1,030 raw platform rows down to 973 valid records—removing 8 blank rows and 22 duplicate `Log_ID` entries, standardizing mixed currency strings (`₹`, `INR`, `K`, `L`) and date formats, filtering impossible funnel outliers (`Clicks > Impressions`), and preserving missing funnel entries as true nulls instead of median-imputing synthetic revenue.
2. **Weighted Pivot Calculated Fields:** Built all ratio KPIs (`Blended_ROAS`, `CTR`, `CPL`, `CAC`) inside Pivot Calculated Fields rather than row-level averages (which distort CPL to ₹130.39 and CAC to ₹454.77 due to small high-cost LinkedIn rows).
3. **Many-to-One Budget Governance (`Budget_Pacing`):** Used `SUMIFS` against `Campaign_Master` at the campaign level to prevent join fan-out across daily logs—flagging a **317.6% overall budget overrun** against ₹84.90 L combined allocated budgets (peaking at **780.1%** on `CMP-11`).
4. **Full-Funnel Bottleneck Analysis:** Identified a **91.2% Click-to-Lead drop-off** (`62.23 L` clicks to `5.48 L` leads) vs. a **32.3% Lead-to-Conversion rate** (`1.77 L` conversions), pointing to landing-page and lead-form friction as the highest-leverage optimization area.

---

## Key Business Recommendations

* **Scale Underfunded High-ROAS Channels:** Email & WhatsApp CRM (`6.05x` vs `5.80x` benchmark), Amazon Sponsored Brands (`4.55x` vs `4.40x`), and Google Search & Shopping (`4.06x` vs `3.80x`) all outperform targets—yet Email & WhatsApp receives only **8.8%** of spend while driving **15.5%** of total revenue.
* **Trim Below-Target Spend:** Meta Ads consumes the largest spend share (**28.6%**) at `2.73x` vs `2.80x` benchmark, while LinkedIn delivers `2.43x` vs `2.50x`. Reallocating spend away from lower-return campaigns like `CMP-10` (`3.13x`) and `CMP-05` (`3.17x`) helps lift portfolio efficiency.
* **Enforce Spend Governance:** Reconcile campaign budget periods and introduce automated **85% spend-cap alerts** before campaigns breach allocated limits.
* **Fix Click-to-Lead Friction:** Prioritize landing-page speed, message match, and shorter lead capture forms over top-of-funnel impression volume.

---

## Workbook Architecture (`Marketing_Campaign_Analytics_Project.xlsx`)

| Sheet Tab | Purpose |
| :--- | :--- |
| **`Dashboard`** | Interactive executive view with 6 dynamic KPI cards, 4 charts, 4 Slicers, Date Timeline, and Key Insights |
| **`What_If_Simulator`** | Dynamic channel reallocation model, Current vs. Projected chart, and `FORECAST.LINEAR` December projection |
| **`Budget_Pacing`** | Campaign-level `SUMIFS` governance table tracking spend vs. allocated budget and utilization status |
| **`Pivot Tables`** | 5 connected Pivot Tables with weighted Calculated Fields and a dynamic Funnel helper table |
| **`Cleaned Data`** | Final 973-row structured table (`Table1`) enriched via `XLOOKUP` and financial/funnel formulas |
| **`Raw_Campaign_Logs`** | Original 1,030-row uncleaned ad platform export |
| **`Campaign_Master`** | Reference table for 15 campaigns (objectives, verticals, audiences, allocated budgets) |
| **`Channel_Rate_Card`** | Reference table for 6 platforms (left-lookup channel names, agency fees, benchmark ROAS, target CTR) |

---

## How to Use the Workbook

1. Download **`Marketing_Campaign_Analytics_Project.xlsx`** from this repository and open it in desktop MS Excel (Microsoft 365 / Excel 2021+ recommended for `XLOOKUP` and `FORECAST.LINEAR`).
2. Start on **`Dashboard`** and click any Slicer (`Channel_Name`, `Campaign_Objective`, `Target_Audience`, `Industry_Vertical`) or the **`Campaign_Date`** Timeline to filter all KPIs and charts dynamically.
3. Switch to **`What_If_Simulator`** and adjust the yellow **`Budget_Shift_Pct`** cells (`E2:E7`) to test custom reallocation scenarios in real time.

---

### Tools & Skills Used
`MS Excel` · `Power Query` · `Pivot Tables & Calculated Fields` · `XLOOKUP` · `SUMIFS` · `FORECAST.LINEAR` · `Interactive Slicers & Timeline` · `Marketing Mix & ROAS Modeling`
