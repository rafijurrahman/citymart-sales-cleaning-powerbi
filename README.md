<p align="left">
  <img src="assets/logo.png" alt="CityMart Trading logo (fictional brand)" width="200" />
</p>

# CityMart Trading Data Cleaning & Sales Audit: Case Study (Sample Data Project)

> **Sample Data Notice:** This is a **Sample Data Project**. CityMart Trading is a fictional Bangladeshi trading company created for portfolio demonstration. The raw Excel/CSV sales table is synthetic and deliberately dirty. No real client or company data is used.

## 1. Business Problem

When sales teams enter daily orders manually into Excel without validation rules, reporting breaks down. Date formats mix (`DD/MM/YYYY`, `YYYY-MM-DD`, text dates), phone numbers lose leading zeros or digits, region names carry typos, product names drift across variants, and entered line totals fail to match `Quantity x Unit Price`.

Building charts directly on top of uncleaned spreadsheets produces inaccurate monthly revenue and misleads management. This case study builds a repeatable Power Query cleaning pipeline in Power BI to transform 5,000 raw dirty rows into 4,850 verified orders, paired with a before-and-after audit dashboard.

## 2. Dataset & Raw Data Issues Detected

The source files (`dataset/messy_sales_raw.xlsx` and `dataset/messy_sales_raw.csv`) contain **5,000 raw rows** across 9 columns (`Order Date`, `Customer Name`, `Phone`, `Product`, `Quantity`, `Unit Price`, `Total`, `Salesperson`, `Region`).

Pre-cleaning profiling detected **8 distinct categories of data dirt**:

| Issue Category | Raw Count | Example / Pattern |
|---|---|---|
| Non-ISO Date Formats | 620 | Mixed `DD-MM-YYYY`, `MM/DD/YYYY`, and text dates |
| Phone Format / Missing Issues | 600 | Missing leading `0`, spaces/dashes, or missing digits |
| Missing Cells (Any Column) | 574 | Blank salesperson, region, or contact fields |
| Region Typos / Case / Blanks | 441 | Misspelled city names, inconsistent casing, blanks |
| Currency / Comma Text Prices | 257 | `"৳1,450"` or `"BDT 2500"` stored as text |
| Raw Line-Total Mismatches (`Total != Qty x Unit Price`) | 248 | Manual multiplication or extra-zero entry errors |
| Text / Unit Quantities | 203 | `"3 pcs"`, `"2 units"`, or text numbers |
| Product Name Variants | 203 | Spacing, casing, and naming drift across 46 core SKUs |
| Exact Duplicate Rows | 150 | Identical transactions entered twice |

## 3. Power Query Cleaning & Audit Pipeline

1. **Date & Text Normalization:** Parsed four mixed date formats into clean ISO `Date` type (`YYYY-MM-DD`), trimmed whitespace, and standardized customer and salesperson names (`Unspecified` for blank salesperson entries).
2. **Numeric Extraction:** Stripped currency symbols (`৳`, `BDT`) and commas from `Unit Price` and `Total`, and extracted numeric `Quantity` from unit-suffixed strings.
3. **Dimension Standardization:** Mapped region typos and case variations into 5 clean regions (`Dhaka`, `Chattogram`, `Rajshahi`, `Khulna`, `Sylhet`) and unified 203 product name variants into 46 clean products.
4. **Deduplication & Arithmetic Verification:** Removed **150 exact duplicate rows** (leaving **4,850 clean orders**), recalculated `Clean Total = Quantity * Unit Price`, and computed `Variance = Entered Total - Clean Total` to isolate **384 total mismatches fixed** and **184 invalid/missing phone records**.
5. **Custom Brand Theme:** Applied `assets/citymart-trading-powerbi-theme.json` (burgundy `#8C2F39`, dark burgundy `#5E1F27`, gold `#D9A441`, slate `#46586B`, cream `#FAF3EC`).

## 4. Key Analytical Findings

1. **Clean Revenue & Volume (2025):** Verified sales total **৳18.2M** across **4,850 clean orders** (**10,184 units sold**, **৳3,748 AOV**, **46 distinct products**).
2. **Regional & Product Leaders:** Dhaka leads at **৳6.6M**, followed by Chattogram (৳3.1M), Rajshahi (৳2.8M), Khulna (৳2.3M), and Sylhet (৳1.6M). *Ceiling Fan 56 inch* is the top product at **৳3.22M**, followed by *Rice Cooker 2.2L* (৳1.54M) and *Blender 500W* (৳1.22M).
3. **Top Salespeople:** *Arif Chowdhury* leads clean revenue at **৳3.76M**, followed by *Sharmin Akter* (৳2.93M) and *Tanvir Hasan* (৳2.74M), while `Unspecified` accounts for ৳0.60M where salesperson names were left blank.
4. **Prevented Reporting Distortion:** Without Power Query cleaning, entered totals inflated several monthly sums (e.g., October and December), with individual line variances as high as `+৳156,600` (entered ৳174,000 vs clean ৳17,400 on 12 units at ৳1,450).

## 5. Business Recommendations

* **Lock Excel Input Templates:** Add Excel Data Validation dropdowns for `Region`, `Product`, and `Salesperson`, and replace manual `Total` entry with a locked formula (`=Quantity*UnitPrice`).
* **Enforce 11-Digit Phone Formatting:** Format the phone column as Text with an 11-digit validation rule (`01XXXXXXXXX`) to prevent the 184 missing/invalid contact records.

## 6. Report Pages & Power BI Desktop Captures

### Page 1: Clean Sales Overview
Presents clean revenue (৳18.2M), clean orders, units sold, AOV, monthly 2025 trend, standardized region revenue, top 10 products, and salesperson performance.

![Clean Sales Overview](screenshots/01-clean-sales-overview.png)

### Page 2: Data Cleaning Audit
Displays raw data issue counts across all 5,000 rows, monthly Entered Total vs Clean Recalculated Total, and a transaction-level audit log with exact variances and phone status flags.

![Data Cleaning Audit](screenshots/02-data-cleaning-audit.png)

## 7. How to Open & Explore

1. Download `pbix/CityMartSalesClean.pbix` and open it in **Power BI Desktop** (click **Transform Data** to inspect the Power Query M steps).
2. Inspect the original raw inputs in `dataset/messy_sales_raw.xlsx` and `dataset/messy_sales_raw.csv`.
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
