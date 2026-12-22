# Marketing Campaign Performance Analytics & Budget Simulator (MS Excel)

An end-to-end marketing analytics model, interactive executive dashboard, and budget reallocation simulator built in MS Excel covering **973 deduplicated campaign logs** across **15 campaigns** and **6 channels** (Jan–Nov 2026).

---

## Executive Dashboard
![Executive Dashboard](dashboard_preview.png)

## Key Portfolio Metrics (Jan–Nov 2026)

| Metric | Value | Calculation Method |
| :--- | :---: | :--- |
| **Net Spend** | ₹2.70 Cr | `Ad_Spend × (1 + Agency_Fee_Pct)` |
| **Attributed Revenue** | ₹9.31 Cr | Sum of cleaned revenue logs |
| **Blended Net Profit** | ₹6.62 Cr | `Attributed_Revenue − Net_Spend` (Pivot Calculated Field) |
| **Blended ROAS** | 3.45x | `SUM(Attributed_Revenue) / SUM(Net_Spend)` |
| **Overall CTR** | 3.08% | `SUM(Clicks) / SUM(Impressions)` |
| **Blended CPL / CAC** | ₹49.22 / ₹152.44 | Weighted spend divided by total Leads / Conversions |

---

## Analytical & Technical Highlights

1. **Data Hygiene Over Cosmetic Fixes:** Deduplicated 22 repeated `Log_ID` records, standardized mixed currency strings (`₹`, `INR`, `K`, `L`) and date formats, and intentionally preserved missing funnel metrics as true nulls instead of median-imputing synthetic revenue.
2. **Weighted Pivot KPIs:** Built ratio metrics via Pivot Calculated Fields rather than row-level averages (which distort CPL to ₹130+ and CAC to ₹454+ due to small high-cost LinkedIn logs).
3. **Fan-Out-Free Budget Pacing:** Structured a many-to-one `SUMIFS` governance table comparing campaign-level actuals against `Campaign_Master` budgets—flagging a **317.6% overall budget overrun** against ₹84.90 L allocated budgets (peaking at 780.1% on `CMP-11`).
4. **Funnel Diagnosis:** Identified a **91.2% Click-to-Lead drop-off** (62.23 L clicks to 5.48 L leads) vs. a strong **32.3% Lead-to-Conversion rate** (1.77 L conversions), pinpointing landing-page friction as the primary growth lever.

---

## Predictive What-If Simulator & Dec 2026 Forecast
![What-If Simulator](simulator_preview.png)

* **Near Budget-Neutral Reallocation:** Shifting spend (+25% Email & WhatsApp CRM, +20% Amazon Sponsored Brands, +5% Google Search; trimming Meta -10%, LinkedIn -15%, YouTube -10%) projects **+₹41.03 L (+4.4%)** incremental revenue and lifts Blended ROAS from **3.45x to 3.60x** at virtually identical spend (+₹31.7K).
* **Partial-Month Forecast Catch:** Running `FORECAST.LINEAR` across Jan–Nov artificially pulled December down to ₹82.08 L because November logs end on 22 Nov 2026. Adjusting the regression to the **10 complete months (Jan–Oct)** produced a cleaner **₹91.53 L** December baseline.

---

## Files Included
* `Marketing_Campaign_Analytics_Project.xlsx` — Full interactive workbook (`Dashboard`, `What_If_Simulator`, `Budget_Pacing`, `Cleaned Data`, `Pivot Tables`, and raw/master reference tabs).
* `Dashboard_Summary.pdf` — Quick 2-page visual snapshot for mobile viewing.
