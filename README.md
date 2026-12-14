# CityMart Trading Data Cleaning & Sales Audit (Sample Data Project)

**Note:** This is a **Sample Data Project**. CityMart Trading is a fictional Bangladeshi trading company created for portfolio demonstration. No real client or company data is used.

## Overview

This project starts with 5,000 raw, manually entered sales rows (`messy_sales_raw.xlsx` and `messy_sales_raw.csv`) containing mixed date formats, broken phone numbers, duplicate entries, region typos, currency strings, and incorrect line totals. Using Power Query, the raw table is cleaned into 4,850 verified orders and paired with a before-and-after audit dashboard in Power BI.

## Key Results (From Sample Dataset)

* **Raw Rows Loaded:** 5,000
* **Exact Duplicates Removed:** 150
* **Clean Orders:** 4,850 (৳18.2M clean total revenue, 10,184 units sold, ৳3,748 AOV, 46 distinct products)
* **Line Total Mismatches Fixed:** 384 rows where `Entered Total != Qty x Unit Price`
* **Phone Issues Flagged:** 184 invalid or missing phone numbers

## What Was Built

* **Power Query Cleaning Pipeline:** Standardized non-ISO dates (620 rows), parsed currency/comma text prices (257 rows), cleaned text/unit quantities (203 rows), unified product name variants (203 rows) and region typos (441 rows), deduplicated 150 rows, and recalculated clean totals.
* **Before & After Audit Table:** Built an audit log comparing `Entered Total` vs `Clean Total` with exact `Variance` and `Phone Status` flags so finance or operations teams can inspect every corrected transaction.
* **2-Page Report:**
  1. `Clean Sales Overview`: Clean monthly revenue trend (2025, BDT), standardized region breakdown, top 10 products, and salesperson performance.
  2. `Data Cleaning Audit`: Raw data issue counts, monthly entered vs recalculated total comparison, and a transaction-level mismatch audit log.

## Dashboard Screenshots

### 1. Clean Sales Overview
![Clean Sales Overview](screenshots/01-clean-sales-overview.png)

### 2. Data Cleaning Audit
![Data Cleaning Audit](screenshots/02-data-cleaning-audit.png)

## Repository Contents

* `pbix/CityMartSalesClean.pbix`: Full Power BI Desktop file with Power Query transformations
* `pdf/CityMartSalesClean.pdf`: Exported 2-page PDF report
* `screenshots/`: Power BI Desktop window captures for both pages
* `dataset/`: Raw dirty source files (`messy_sales_raw.xlsx`, `messy_sales_raw.csv`)
