# SalesOps-Excel-Analytics-Minor-Project
Sales Operations Analytics minor project completed in Google Sheets / Excel as part of the **Unlox Academy (DA/DS Track)** assessment (30 questions · 100 marks). Built on a 5-table retail dataset (`Orders`, `Customers`, `Products`, `Sales_Reps`, and `Targets`) covering messy real-world records across 6 Indian cities.

## Workbook Overview

| Sheet | Scope / Notes |
| :--- | :--- |
| `Orders` | ~2,000 order records plus helper columns (`pdt_category`, `cust_segment`, `unique_rep_id`, `rev_of_unique_reps`, `age`, `sales_region`, `unit_cost`, `profit_margin`) |
| `Customers` | Customer master data (`customer_id`, `segment`, `city`, `age`) |
| `Products` | Product catalog (`product_id`, `category`, `unit_cost`, `unit_price`, `is_active`) |
| `Sales_Reps` | Sales representative directory (`rep_id`, `rep_name`, `region`, `team_lead_id`) |
| `Targets` | Monthly rep targets (`Jan-24` through `Dec-24`) |

## Assessment Sections

- **Q1 — Lookup Functions (`Q1_Lookups`):** `VLOOKUP`, `INDEX-MATCH`, chained lookups, and reference checks.
- **Q2 — Data Cleaning & Quality Diagnostics (`Q2_Cleaning`):** Duplicate detection, whitespace/case checks, referential integrity, and discontinued SKUs.
- **Q3 — Conditional Aggregation (`Q3_Aggregation`):** `SUMIFS`, `COUNTIFS`, `AVERAGEIFS`, and conditional logic (`Q3.1–Q3.6` completed: `1,217,239.01` | `722` | `13,981.40156` | `3,342,678.55` | `Below` | `982,568.40`).
- **Q4 — Pivot Tables (`Q4_Pivot`):** 2D pivots, `% of row` breakdowns, date grouping, and profit margin analysis:
  - **Q4.1:** `1,314,107.39`
  - **Q4.2:** `216,421.52` (max single rep-month value from the `order_date` Year-Month × `sales_rep_id` pivot grid, excluding Grand Totals)
  - **Q4.3:** North `sales_region` Apparel share via pivot `% of row`
  - **Q4.4:** Q4 2024 (`Oct–Dec`) revenue via quarter-grouped pivot / `SUMIFS`
  - **Q4.5:** `44.88%` average `profit_margin` for `Delhi` orders (using `unit_cost` via `VLOOKUP`, `profit_margin = (unit_price - unit_cost) / unit_price`, and `AVERAGEIFS` to work around Google Sheets calculated-field `AVERAGE` limits)
- **Q5 — Advanced Analytics (`Q5_Advanced`):**
  - **Q5.1 (Rank #7 rep):** `Amit Singh`
  - **Q5.2 (Cumulative revenue through 2024-08-31):** `18050689.6`
  - **Q5.3 (2nd highest revenue product in West):** `Smart Watch`
  - **Q5.4 (Top 5 reps by revenue):** `Neha Desai | Shalini Patel | Deepak Shah | Nisha Menon | Arun Iyer`
  - **Q5.5 (Highest single Bengaluru + Grocery order):** `22134`

## Key Notes & Caveats

- Raw data sheets were left intact; lookups, rankings, and margin calculations were placed in helper columns on `Orders` (`O:V`) and answer cells on each question tab.
- Google Sheets Pivot Table calculated fields do not expose `AVERAGE` directly, so `Q4.5` uses a helper column plus `AVERAGEIFS` while keeping the underlying formula auditable.
- Exported/worked from `Copy of 13548664-Excel_Minor_Project.xlsx`.
