<p align="left">
  <img src="assets/logo.png" alt="CityMart Trading logo (fictional brand)" width="200" />
</p>

# CityMart Trading Data Cleaning & Sales Audit

## Business Problem

CityMart Trading records its daily wholesale and retail orders manually inside spreadsheets (`messy_sales_raw.xlsx` and `messy_sales_raw.csv`). Without input validation rules, five thousand rows of 2025 order logs piled up errors across every column:

* Dates arrived in four conflicting text layouts (`YYYY-MM-DD`, `DD-MM-YYYY`, slashes, and localized strings), breaking monthly trend charts.
* Currency labels (`৳`, `BDT`) and commas sat inside numeric price columns, while quantity strings mixed numbers with text like `"3 pcs"` or written words like `"five"`.
* Typos and extra trailing letters split six Bangladeshi regions (`Dhakaa`, `Chattogramm`, `Sylhett`) and drifted across 203 product-name spelling variants.
* Manual total calculations failed to match `Quantity x Unit Price`, and 150 identical transactions were entered twice.

Building a sales report directly on raw exports would overcount revenue, miss missing contacts, and distort regional leaderboards. I built an automated Power Query (M) cleaning pipeline inside Power BI Desktop to normalize all 5,000 raw rows into verified orders and expose every mismatch on a two-page before-and-after audit dashboard.

---

## Key Analytical Findings

### 1. From 5,000 dirty rows to 4,850 verified orders
Removing 150 exact duplicate transactions leaves 4,850 unique orders totaling ৳18.2M in clean verified revenue across 10,184 units sold (৳3,748 average order value, 46 standardized SKUs). Uncleaned source data contained 3,277 injected dirty fields across 45,000 individual data cells (7.3%).

### 2. Eight categories of raw spreadsheet defects quantified
Profiling the 5,000 raw rows exposed exact failure rates across manual data entry:
* Non-ISO date formats: 620 rows
* Phone format or missing-digit issues: 600 raw rows (after stripping `+880` prefixes and separators, 184 cleaned orders still remain Invalid Length or Missing)
* Missing cells across any column: 574 entries (150 phones, 149 entered totals, 148 salespersons, 145 regions)
* Region typos, casing errors, or blanks: 441 rows
* Currency or comma text inside prices: 257 rows
* Raw line-total arithmetic mismatches (`Total != Qty x Unit Price`): 248 rows (rising to 384 total discrepancies fixed once text totals and missing totals are counted)
* Text or unit-suffixed quantities: 203 rows
* Product name spelling variants: 203 rows

### 3. Single-row cashier math errors inflate monthly sales peaks
Comparing `Entered Total (Raw Sum)` against `Clean Total Revenue` by month shows how silent spreadsheet math skews executive reviews, especially in May, July, August, October, and December. Auditing row-level variances surfaced massive 10x extra-zero mistakes:
* 2025-10-30 (*Aminul Sheikh*, *Backpack 30L*): 12 units x ৳1,450 = ৳17,400 clean total, entered manually as ৳174,000 (+৳156,600 variance).
* 2025-07-17 (*Ashraful Ali*, *Gas Stove Double Burner*): 4 units x ৳4,250 = ৳17,000 clean total, entered as ৳170,000 (+৳153,000 variance).
* 2025-05-25 (*Imran Chowdhury*, *Smart Watch Basic*): 4 units x ৳2,450 = ৳9,800 clean total, entered as ৳98,000 (+৳88,200 variance).

### 4. Clean sales structure across regions, SKUs, and sales reps
Once standardized, clear business patterns emerge across 2025:
* Regional revenue: Dhaka leads at ৳6.6M, ahead of Chattogram (৳3.1M), Rajshahi (৳2.8M), Khulna (৳2.3M), and Sylhet (৳1.6M).
* Top product leaders: *Ceiling Fan 56 inch* dominates at ৳3.22M (double #2 *Rice Cooker 2.2L* at ৳1.54M, followed by *Blender 500W* at ৳1.22M and *Voltage Stabilizer 1000VA* at ৳1.18M).
* Salesperson ranking: *Arif Chowdhury* leads at ৳3.76M, followed by *Sharmin Akter* (৳2.93M), *Tanvir Hasan* (৳2.74M), and *Farhana Rahman* (৳2.61M). Blank salesperson entries map explicitly to `Unspecified` (৳0.60M) so missing metadata stays visible inside company totals.

---

## Business Recommendations

1. Replace manual `Total` entry in Excel with a locked formula. All top audit variances (up to +৳156,600 on one receipt) come from staff manually multiplying quantity by price and typing an extra zero. Locking the `Total` column to `=Quantity*UnitPrice` removes 248+ arithmetic errors at the source.
2. Add Excel Data Validation dropdowns for `Region`, `Product`, and `Salesperson`. Requiring staff to pick from the 46 canonical SKUs, 6 standardized regions, and 8 rep names eliminates the 441 region typos, 203 product variants, and ৳0.60M of unattributed `Unspecified` sales.
3. Enforce an 11-digit text validation mask on customer phone numbers. Setting Excel validation to accept only `01XXXXXXXXX` (text length 11 starting with `"01"`) catches the 184 missing/broken contact numbers before invoices close.
4. Add duplicate order detection warnings before daily sheet close. Highlighting identical `(Order Date, Customer, Product, Quantity)` rows catches double-entries like the 150 removed duplicate rows inside the same shift.

---

## Power Query (M) Pipeline & Audit Architecture

I built reusable helper functions directly inside the `clean_sales` Power Query M script (`Table.Distinct` deduplication followed by custom record transforms) so refreshing new monthly sheets takes one click:

* `CollapseSpaces` & `CleanRegion`: trims leading/trailing whitespace, removes trailing periods, and normalizes misspelled variants (`dhakaa` to `Dhaka`, `chattogramm` to `Chattogram`, blank values to `Unspecified`).
* `ParseDate`: branches cleanly across `-` vs `/` separators and checks 4-digit year positions to parse both `"en-US"` and `"en-GB"` mixed dates without throwing locale errors.
* `ParseQty` & `ParseMoney`: strips `"pcs"`, converts English number words (`"one"` through `"ten"`), strips `Character.FromNumber(2547)` (`৳`), `"BDT"`, and commas before casting numeric types.
* `CleanProduct`: maps lowercase normalized names against a 46-item canonical `ProductMap` lookup dictionary.
* `CleanPhoneDigits`: extracts digits `0..9`, normalizes `880` 13-digit prefixes down to local 11-digit `01XXXXXXXXX` format, and tags every row with `Phone Status` (`Valid`, `Invalid Length`, or `Missing`).
* Audit columns: calculates `Clean Total = Quantity * Unit Price`, `Total Variance = Entered Total - Clean Total`, and tags `Total Audit Status` (`Match`, `Mismatch`, or `Missing Entered Total`).

Custom styling follows `assets/citymart-trading-powerbi-theme.json` (burgundy `#8C2F39`, dark burgundy `#5E1F27`, gold `#D9A441`, slate `#46586B`, cream `#FAF3EC`).

---

## Report Pages & Power BI Desktop Captures

### 1. Clean Sales Overview
Clean KPIs (৳18.2M revenue, 4,850 orders, 10,184 units, ৳3,748 AOV, 46 products), 2025 monthly trend, standardized region bars, top 10 products, and salesperson ranking.

![Clean Sales Overview](screenshots/01-clean-sales-overview.png)

### 2. Data Cleaning Audit
Before-and-after metrics (5,000 raw rows, 150 duplicates removed, 4,850 clean orders, 384 mismatches fixed, 184 invalid/missing phones), raw issue counts, monthly Entered Total vs Clean Total comparison, and a transaction-level audit table.

![Data Cleaning Audit](screenshots/02-data-cleaning-audit.png)

### 3. Salesperson & Region Mix
Breaks down clean orders by phone validation status (4,666 Valid at 96.2%, 145 Missing at 3.0%, and 39 Invalid Length at 0.8%), unit volume across all 7 standardized regions (3,602 units in Dhaka down to 281 Unspecified), and a full salesperson-by-region revenue matrix totaling ৳18,178,520.

![Salesperson & Region Mix](screenshots/03-salesperson-and-region-mix.png)

---

## How to Open & Files Included

1. Download `pbix/CityMartSalesClean.pbix` and open it in Power BI Desktop (click **Transform Data** to inspect every Power Query M function step by step).
2. Inspect the original raw files in `dataset/messy_sales_raw.xlsx` and `dataset/messy_sales_raw.csv`, or open `pdf/CityMartSalesClean.pdf` for a 2-page PDF export.

```text
citymart-sales-cleaning-powerbi/
├── assets/          # Brand logos (PNG/SVG) and Power BI theme JSON
├── dataset/         # messy_sales_raw.xlsx, messy_sales_raw.csv
├── pbix/            # CityMartSalesClean.pbix
├── pdf/             # CityMartSalesClean.pdf (2-page export)
├── screenshots/     # Power BI Desktop window captures (3 pages)
└── README.md
```

---

> **Sample Data Notice:** This is a Sample Data Project. CityMart Trading is a fictional Bangladeshi trading company created for portfolio demonstration. The raw spreadsheet data is synthetic and deliberately dirty. No real client or company data is used.
