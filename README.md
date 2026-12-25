# E-COMMERCE-DASHBOARD-ANALYSIS
Power BI dashboard analyzing 153K+  retail sales records across 13 stores (2023–2025)—comparing Tier 2 vs. Tier 3 store productivity, discount efficiency, festive trends, and at-risk stores.
# Retail & E-Commerce Sales Analytics (Power BI)

## Executive Summary
End-to-end **Power BI** retail analytics project analyzing **153,419 transaction rows** (**57,262 unique bills**, **32,740 unique customers**, **13 stores**) from **January 1, 2023 to March 19, 2025** (`FY2022-23` through `FY2024-25`, including partial-period flags in 2025). The report evaluates revenue performance, store-tier productivity, promotional discounting ROI, festive campaign contribution, customer retention segments, and store-level risk.

> **Scope & Caveat:** `2025` data in `BIBA.xlsx` runs through **March 19, 2025** (partial year, flagged via `IS_PARTIAL_PERIOD`). YoY/period comparisons should account for partial-period coverage before operational sign-off.

---

## Core Skills & Tooling (ATS-Aligned)
- **BI & Visualization:** Power BI Desktop, KPI Cards, Matrix/Tabular Reporting, Bar/Column/Line/Area Charts, Bubble/Scatter Visuals, Stacked Composition Charts, Conditional Formatting, Cross-Filtering & Slicers
- **Data Modeling & Calculations:** Star/Analytical Table Design, DAX Measures & Ratios (Gross/Net Sales, Discount %, Sales-per-Discount Efficiency, YoY/Period Comparisons, Store Ranking, Risk Scoring)
- **Data Engineering & QA:** Excel/Tabular Ingestion (`Sales_Clean`), Data Quality Auditing (`FLAG_NEGATIVE_DISCOUNT`, `FLAG_SALES_WITH_ZERO_QTY`, `IS_PARTIAL_PERIOD`), Segmentation (`TIER`, `ADL_SEGMENT`, `NEW_EXISTING_CUSTOMER`, `FESTIVE_TAGS`)
- **Business Analytics:** Store Unit Economics (Revenue per Store), Promotional ROI Analysis, Cohort/Lifecycle Mix, Exception & Risk Identification

---

## Dataset & Data Quality Audit (`Sales_Clean`)
- **Granularity:** Transaction-line retail sales table (`153,419` rows × `33` columns)
- **Store Coverage:** `13` stores across **Tier 2** (`3` stores: `VJ2`, `GUN`, `VJ3`) and **Tier 3** (`10` stores: `VZ2`, `RJY`, `KDP`, `ONG`, `PDK`, `NEL`, `KAK`, `TIR`, `VZ3`, `KAO`), spanning `ACTIVE` (`152,229` rows) and `CLOSED` (`1,190` rows) statuses, and `NON-MALL` (`147,840`), `UNKNOWN` (`4,389`), and `EBO` (`1,190`) store types
- **Customer & Lifecycle Fields:** `CUSTOMER_ID`, `NEW_EXISTING_CUSTOMER` (`EXISTING` vs. `NEW`), `MEMBER_STATUS` (`ACTIVE`, `SUSPENDED`, `NON-MEMBER`), `OT_MT` (`MULTI TIMER`, `ONE TIMER`), `ADL_SEGMENT` (`ACTIVE`, `LAPSED`, `DORMANT`, `NON-MEMBER`), `ABOUT_TO_DORMANT_LAPSED`, `VISITS`
- **Merchandising & Campaigns:** `DIVISION` (e.g., `SKD`, `MNM`, `CRB`, `COR`, `KID`, plus `UNMAPPED`), `F_FIT_Kurta`, `QUANTITY`, `GROSS_SALES`, `DISCOUNT`, `NET_SALES`, `FESTIVE_TAGS` (`OTHERS`, `EID-23`, `EID-24`, `UGADI-23`, `UGADI-24`)
- **Automated Data Quality Flags Verified:**
  - `FLAG_NEGATIVE_DISCOUNT`: `3` flagged rows (`YES`)
  - `FLAG_SALES_WITH_ZERO_QTY`: `123` flagged rows (`YES`)
  - `IS_PARTIAL_PERIOD`: `2,197` flagged rows (`YES`)

---

## How the Analysis & Matrices Were Built
1. **KPI & Revenue Baseline:** Aggregated `GROSS_SALES` (**₹46.95 Cr** / `469,501,768.10`), `NET_SALES` (**₹36.23 Cr** / `362,349,573.10`), and `DISCOUNT` (**₹10.72 Cr** / `107,152,195.00`, overall discount rate **22.82%**).
2. **Unit-Economics Normalization (Avoiding Size Bias):** Compared raw tier totals against **store-count-normalized averages** (`Net Sales / Unique Stores`) so Tier 3's 10-store footprint did not mask Tier 2's per-store output.
3. **Discount Efficiency & Risk Matrix:** Built a store-level matrix combining `NET_SALES`, `DISCOUNT`, effective discount rate (`DISCOUNT / GROSS_SALES`), **Sales-per-Discount** (`NET_SALES / DISCOUNT`), and rank/risk indicators to flag stores with heavy discounting and weak revenue return.
4. **Temporal & Campaign Matrix:** Sliced `NET_SALES`, bill counts (`BILL_NUMBER`), `QUANTITY`, and `VISITS` across `BILL_YEAR` (`2023`, `2024`, `2025`), half-year splits (`H1`/`H2`), and `FESTIVE_TAGS`.
5. **Customer Mix & Retention Matrix:** Segmented revenue and bills across `NEW_EXISTING_CUSTOMER`, `OT_MT`, and `ADL_SEGMENT` to separate acquisition volume from repeat/lapsed exposure.

---

## Verified Findings & Quantified Insights

### 1. Store Tier Productivity vs. Footprint
| Tier | Stores | Transactions | Net Sales | Avg. Net Sales / Store | Discount % (`DISCOUNT / GROSS`) |
|---|---:|---:|---:|---:|---:|
| **Tier 2** | 3 | 64,347 | ₹16.40 Cr | **₹5.47 Cr** | 21.97% |
| **Tier 3** | 10 | 89,072 | ₹19.83 Cr | **₹1.98 Cr** | 23.51% |

- **Key Takeaway:** Tier 3 leads total Net Sales only because it has more than triple the store count, whereas **Tier 2 delivers ~2.75× higher Net Sales per store**.

### 2. Store-Level Outliers & High-Risk Discounting
- **Top Revenue Stores:** `VJ2` (Tier 2, **₹12.40 Cr** Net Sales, 21.61% discount rate) and `VZ2` (Tier 3, **₹6.37 Cr**, 19.55% discount rate).
- **Highest-Risk / Lowest-Efficiency Store:** **`VZ3`** (Tier 3) records the highest discount rate (**28.88%**, ₹3.11 Cr discount on ₹10.78 Cr gross), **₹76.64L** Net Sales, and the lowest **Sales-per-Discount** ratio (**2.46×**)—indicating heavy price concessions without proportional revenue efficiency.

### 3. Yearly Trajectory & Partial-Period Context
| Year | Bills | Gross Sales | Net Sales | Total Discount | Visits |
|---|---:|---:|---:|---:|---:|
| **2023** | 25,759 | ₹20.75 Cr | ₹16.68 Cr | ₹4.07 Cr | 1,433,347 |
| **2024** | 26,036 | ₹21.33 Cr | ₹16.04 Cr | ₹5.29 Cr | 1,172,392 |
| **2025** *(through Mar 19)* | 5,467 | ₹4.87 Cr | ₹3.52 Cr | ₹1.36 Cr | 291,145 |

- **Key Takeaway:** Discounting rose from ₹4.07 Cr (2023) to ₹5.29 Cr (2024) while Net Sales dipped slightly (₹16.68 Cr → ₹16.04 Cr) and visits declined, signaling diminishing returns from blanket discounting.

### 4. Festive Campaign Contribution
- **Non-Festive Baseline (`OTHERS`):** ₹32.79 Cr Net Sales across 51,817 bills (core ongoing demand).
- **Festive Tags:** `EID-23` (₹1.45 Cr, 2,209 bills), `EID-24` (₹1.10 Cr, 1,776 bills), `UGADI-23` (₹0.84 Cr, 1,346 bills), and `UGADI-24` (₹0.06 Cr, 114 bills).

### 5. Customer Lifecycle & Retention Exposure
- **New vs. Existing:** `EXISTING` customers generated **₹23.51 Cr** (35,789 bills; 16,358 unique IDs) vs. `NEW` customers at **₹12.72 Cr** (21,473 bills; 20,662 unique IDs).
- **Lifecycle Segments (`ADL_SEGMENT`):** `ACTIVE` (₹19.64 Cr, 13,678 customers), `LAPSED` (₹12.55 Cr, 15,394 customers), `DORMANT` (₹3.83 Cr, 3,667 customers), and `NON-MEMBER` (₹0.22 Cr, 511 bills).

---

## Dashboard Pages & Visual Polish Notes
- **Executive / KPI Overview:** Gross/Net sales, discount %, goal tracking, and store-count/risk cards.
- **Store & Discount Matrix:** Store-level sales, discount %, Sales-per-Discount conditional formatting, and YoY store comparisons.
- **Festive & Period Trends:** Half-year (`H1`/`H2`), monthly, and `FESTIVE_TAGS` breakdowns.
- **Weekday, Bubble & Tier Views:** Day-of-week sales, discount-vs-volume bubble mapping, Tier 2 vs. Tier 3 comparison, and at-risk store ranking.
- **Visual Cleanup Items Tracked:** Fix clipped header on page 1, collapse Filters/Data panes on export, unify card heights/spacing, and replace the crowded 13-store donut visual with a ranked bar/matrix view.

---

## Repository Contents
- `BIBA.xlsx` (source dataset, subject to GitHub file-size limits)
- Power BI report file (`.pbix`, if uploaded)
- `screenshots/` (report canvas exports)
- `README.md`
