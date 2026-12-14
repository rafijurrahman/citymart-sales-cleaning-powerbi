<p align="left">
  <img src="assets/logo.png" alt="CityMart Trading logo (fictional brand)" width="200" />
</p>

# CityMart Trading Data Cleaning & Sales Audit (Sample Data Project)

> **Sample Data Notice:** This is a **Sample Data Project**. CityMart Trading is a fictional Bangladeshi trading company created for portfolio demonstration. No real client, sales, or customer data is used.

## Business Context

Manual spreadsheet entry produces messy operational data: inconsistent date formats, currency symbols inside numeric fields, misspelled region names, duplicate rows, and arithmetic errors where entered totals do not match `Quantity x Unit Price`. Reporting directly on uncleaned data produces false revenue numbers.

This project takes 5,000 raw, dirty sales rows (`messy_sales_raw.xlsx` and `messy_sales_raw.csv`), cleans and standardizes them through Power Query into 4,850 verified orders (2025, BDT), and documents every fix in a before-and-after Power BI audit report.

## Headline Numbers (Before & After Audit)

| Metric | Value | Notes |
|---|---|---|
| Raw Rows Loaded | 5,000 | Mixed formats, typos, duplicates, and missing fields |
| Exact Duplicates Removed | 150 | Deduplicated in Power Query |
| Clean Verified Orders | 4,850 | ৳18.2M clean revenue, 10,184 units sold, ৳3,748 AOV |
| Total Mismatches Fixed | 384 | Rows where `Entered Total != Qty x Unit Price` |
| Phone Issues Flagged | 184 | Invalid or missing customer phone numbers |
| Distinct Standardized Products | 46 | Unified from 203 product name variants |

## Data Cleaning Steps (Power Query)

1. **Issue Detection:** Flagged 620 non-ISO date formats, 600 phone format/missing issues, 574 missing cells, 441 region typos/case/blank entries, 257 currency/comma text prices, 248 raw line-total mismatches, 203 text/unit quantities, and 203 product name variants.
2. **Standardization:** Parsed mixed dates into ISO `YYYY-MM-DD`, stripped currency symbols and commas from prices, extracted numeric quantities, normalized region names (`Dhaka`, `Chattogram`, `Rajshahi`, `Khulna`, `Sylhet`), and unified product names.
3. **Deduplication & Recalculation:** Removed 150 exact duplicate records and recalculated `Clean Total = Qty * Unit Price` to isolate variance against `Entered Total`.
4. **Audit Logging:** Built an `audit_summary` table and transaction-level audit log showing exact `Variance` and `Phone Status` (`Valid` vs `Missing`/`Invalid`).

## Report Pages

### 1. Clean Sales Overview
Presents clean total revenue (৳18.2M), monthly 2025 trend, standardized region breakdown (Dhaka leading at ৳6.6M), top 10 products (Ceiling Fan 56 inch at ৳3.22M), and salesperson performance.

![Clean Sales Overview](screenshots/01-clean-sales-overview.png)

### 2. Data Cleaning Audit
Shows counts of all 8 raw data issue types, monthly comparison of Entered Total vs Clean Recalculated Total, and a transaction-level audit table listing mismatches and variances.

![Data Cleaning Audit](screenshots/02-data-cleaning-audit.png)

## How to Open & Explore

1. Download `pbix/CityMartSalesClean.pbix` and open it in **Power BI Desktop** (open **Transform Data** to inspect the Power Query M steps).
2. Inspect the original uncleaned inputs in `dataset/messy_sales_raw.xlsx` and `dataset/messy_sales_raw.csv`.
3. Open `pdf/CityMartSalesClean.pdf` for a static 2-page export.

## Repository Structure

```text
citymart-sales-cleaning-powerbi/
├── assets/          # Brand logos (PNG/SVG) and Power BI theme JSON
├── dataset/         # messy_sales_raw.xlsx, messy_sales_raw.csv
├── pbix/            # CityMartSalesClean.pbix
├── pdf/             # CityMartSalesClean.pdf (2-page export)
├── screenshots/     # Power BI Desktop window captures (2 pages)
└── README.md
```
