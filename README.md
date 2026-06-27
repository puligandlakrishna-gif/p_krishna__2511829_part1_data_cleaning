# Part 1: Business Data Cleaning, Validation & Excel Reporting

## Problem Summary
A retail company exported order-level sales data from multiple internal systems into `raw_orders.xlsx`. The export contains inconsistent text formatting, mixed date formats, duplicate records, missing values, invalid discounts, sales/profit calculation mismatches, and order-status inconsistencies. This project cleans and validates the dataset, documents every issue and business-rule decision, and produces evaluator-friendly summary reports for business review.

## Dataset Description
- **Source file**: `data/raw_orders.xlsx` - 932 order-level records, 21 columns (order/ship dates, customer, segment, region, location, product category/sub-category, ship mode, quantity, unit price, discount, sales, cost, profit, payment status, order status).
- **Time span**: January 2024 - October 2025.
- **Output file**: `data/cleaned_orders.xlsx` - 912 records (after removing 20 exact duplicates) with all original columns plus standardized values, calculated columns, and audit/flag columns.

## Tools Used
- Python (pandas, openpyxl) for data cleaning, validation, calculated columns, and report generation.
- Excel-equivalent techniques applied programmatically: TRIM-style whitespace cleanup, text standardization (find-and-replace equivalent), date parsing across multiple formats, and pivot-table-style aggregations with sorting.
- LibreOffice (headless) used to recalculate and validate the workbooks and to generate screenshots.

## Cleaning Steps Performed
1. Preserved `raw_orders.xlsx` unchanged; all work done in `cleaned_orders.xlsx`.
2. Trimmed extra/leading/trailing spaces and standardized casing (Title Case) across `customer_name`, `segment`, `region`, `state`, `city`, `category`, `sub_category`, `ship_mode`, `payment_status`, `order_status`.
3. Parsed `order_date` and `ship_date` from four mixed formats into a single standard `YYYY-MM-DD` format; flagged missing/invalid dates and ship-before-order cases.
4. Removed 20 exact duplicate rows; flagged (but did not delete) 12 duplicate `order_id` groups (24 rows) with conflicting data for manual review.
5. Parsed discount values (including text percentages like `"70%"`), filled missing discounts with 0 where other sales fields were valid, and flagged discounts outside the allowed 0-30% range.
6. Filled missing `region` and `ship_mode` with `"Unknown"` and flagged them.
7. Added calculated columns: `cleaned_discount`, `calculated_sales`, `calculated_profit`, `profit_margin`, `shipping_delay_days`, `order_month`, `order_year`, and an overall `data_quality_flag` (Clean / Warning / Invalid).

Full detail is in `outputs/cleaning_log.md`.

## Business Rules Applied
| Rule Area | Action |
|---|---|
| Missing region / ship_mode | Filled as "Unknown"; flagged |
| Missing discount | Treated as 0 if other sales fields valid |
| Negative or >30% discount | Flagged invalid; excluded from calculated_sales |
| Cancelled orders / Failed payments | Excluded from completed sales summary |
| Refunded orders | Summarized separately |
| Ship date before order date | Flagged as invalid shipping record |

## Summary of Data Quality Issues Found
- 20 exact duplicate rows; 12 conflicting duplicate order_id groups (24 rows).
- 26 missing region, 22 missing ship_mode, 18 missing discount values.
- 15 negative discounts and 15 discounts above the 30% ceiling (some stored as text percentages).
- 21 records with ship_date earlier than order_date.
- 54 sales-calculation mismatches and 40 profit-calculation mismatches versus the source `sales`/`profit` columns.
- Final breakdown (912 records post-dedup): **756 Clean**, **44 Warning**, **112 Invalid**.

Full breakdown by category is in `outputs/data_quality_report.xlsx`.

## Summary of Final Pivot Reports
`outputs/pivot_summary.xlsx` contains, all on a "completed sales" basis (excludes Cancelled orders and Failed payments) unless noted:
- **Sales and profit by region** (sorted, with chart) - South leads at ~₹18.8L, followed by West and East.
- **Sales and profit by category and sub-category** (sorted within category).
- **Order count by ship mode** (sorted, with chart).
- **Profit margin by customer segment** (sorted by margin) - Home Office segment has the highest margin (~30.3%), Small Business the lowest (~28.8%).
- **Refunded / cancelled / failed orders by region** - both a flat list and a pivoted cross-tab.
- **Monthly sales trend** (chronological, with chart) - revenue ranges roughly ₹1.3L-₹4.7L per month with no single sustained trend direction; October 2025 is a partial month (lower volume).

## Key Business Insights
- Technology has the strongest profit margin among the three categories (~30.3%), narrowly ahead of Furniture and Office Supplies.
- South and West regions generate the most completed-sales revenue; the "Unknown" region bucket (filled-in missing values) accounts for a small but non-trivial ~₹2.4L, suggesting better region capture at the point of sale would meaningfully reduce reporting ambiguity.
- 182 orders (about 20% of the cleaned dataset) are excluded from completed-sales totals due to cancellation or failed payment - a meaningful share of gross order volume never converts to recognized revenue.
- 71 orders were refunded; tracking these separately (per business rule) avoids overstating net revenue if they were merged into the completed-sales total.

## Assumptions and Limitations
- Allowed discount range assumed to be 0-30% based on the distribution of valid values in the data, not a confirmed written policy.
- Conflicting duplicate order_id rows were flagged, not auto-resolved, since no field reliably indicates which version is correct.
- Text standardization corrects casing/spacing variants but cannot catch genuine spelling differences beyond what was observed in this dataset.
- See `outputs/cleaning_log.md` Section 7 for the complete limitations list.

## Screenshots Included
- `screenshots/raw_data_preview.png` - raw dataset before cleaning (selected rows showing blanks, casing/spacing issues).
- `screenshots/cleaned_data_preview.png` - same orders after cleaning, with calculated columns and color-coded data_quality_flag.
- `screenshots/pivot_summary_1.png` - Sales and Profit by Region (sorted, with chart).
- `screenshots/pivot_summary_2.png` - Monthly Sales Trend (chronological, with chart).
