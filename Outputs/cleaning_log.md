# Cleaning Log - Retail Order Data

## Source
`data/raw_orders.xlsx` (932 records, 21 columns). Original file preserved unchanged. All cleaning was performed into a separate file: `data/cleaned_orders.xlsx`.

## 1. Issues Found

- Inconsistent text casing and spacing in `customer_name`, `segment`, `region`, `state`, `city`, `category`, `sub_category`, `ship_mode`, `payment_status`, `order_status` (e.g. `"  North "`, `"SMALL BUSINESS"`, `"east"`, `"Office  Supplies"`).
- `order_date` and `ship_date` stored in four different text formats: `21 Jul 2024`, `08/31/2024` (MM/DD/YYYY), `2024-05-24` (YYYY-MM-DD), `28-11-2024` (DD-MM-YYYY).
- 21 records where `ship_date` is earlier than `order_date`.
- 20 exact duplicate rows (every field identical).
- 12 `order_id` values appearing more than once with conflicting data (different sales, profit, or order_status across the duplicate rows). One order_id (`ORD-2024-10124`) appears three times.
- 25 missing `region` values, 21 missing `ship_mode` values, 18 missing `discount` values.
- 15 negative `discount` values (as low as -0.24) and 15 `discount` values above the allowed 0-30% range (0.55, 0.65, 0.70, 0.85 - two of which were stored as text percentages, e.g. `"70%"`).
- 54 records where reported `sales` does not match `quantity x unit_price x (1 - discount)` by more than ₹1.
- 40 records where reported `profit` does not match `sales - cost` by more than ₹1.
- No missing or unparseable dates were found once all four date formats were accounted for (0 records).

## 2. Cleaning Actions Performed

1. **Text fields**: Collapsed multiple/leading/trailing spaces with TRIM-equivalent logic, then standardized casing to Title Case for all ten text fields. Corrected the one segment value with an internal double space ("Small  Business" -> "Small Business").
2. **Dates**: Parsed both date columns against four known formats and rewrote both as standard `YYYY-MM-DD` text. Added `shipping_delay_days` (ship_date - order_date in days) and flags for missing dates, unparseable text, and ship-before-order cases.
3. **Discount**: Parsed percentage-as-text values (e.g. `"70%"` -> 0.70) into numeric form (`discount_raw_parsed`). Built `cleaned_discount`: missing values were set to 0 (since quantity, unit_price, and sales were all present and valid for those rows); values outside the allowed 0-30% range (negative or >30%) were excluded from the sales calculation (set to 0 in `cleaned_discount`) but the original value is preserved in `discount` and flagged via `discount_negative_flag` / `discount_above_range_flag` for audit.
4. **Duplicates**: Removed the 20 exact duplicate rows (kept first occurrence). Did **not** silently remove the 12 conflicting duplicate order_id groups (24 rows) - all are retained and marked `duplicate_order_id_conflict = TRUE` and `data_quality_flag = "Invalid"` for manual review.
5. **Missing region / ship_mode**: Filled with `"Unknown"` and flagged via `region_missing_flag` / `ship_mode_missing_flag`.
6. **Calculated columns added**: `cleaned_discount`, `calculated_sales`, `calculated_profit`, `profit_margin`, `shipping_delay_days`, `order_month`, `order_year`, `data_quality_flag`, plus supporting flag columns for every issue type listed above.

## 3. Business Rules Applied

| Rule Area | Action Taken |
|---|---|
| Missing region | Filled as "Unknown"; flagged in quality report |
| Missing ship_mode | Filled as "Unknown"; flagged in quality report |
| Missing discount | Treated as 0 (all other sales fields were valid for these rows) |
| Negative discount | Flagged invalid; excluded from calculated_sales (treated as 0) |
| Discount above allowed range (>30%) | Flagged invalid; excluded from calculated_sales (treated as 0) |
| Cancelled orders | Excluded from completed sales summary (`excluded_from_completed_sales = TRUE`) |
| Failed payments | Excluded from completed sales summary |
| Refunded orders | Summarized separately in pivot_summary.xlsx (not merged into completed sales) |
| Ship date before order date | Flagged as invalid shipping record (`ship_before_order = TRUE`) |

## 4. Assumptions Made

- The allowed discount range was assumed to be **0% to 30%** based on the values present in the valid majority of records; anything outside this was treated as a data entry error rather than a legitimate large discount.
- A "completed sales" basis for business reporting excludes any order that is Cancelled **or** has a Failed payment status, even if its order_status is otherwise "Completed" or "Returned" - this most conservatively reflects revenue the business actually realized.
- For exact duplicate rows, the first occurrence was kept; since all fields were identical, the choice of which copy to keep has no effect on any totals.
- For conflicting duplicate order_id groups, no row was assumed to be more "correct" than another - all were preserved and flagged rather than guessed at, per the requirement not to silently resolve conflicts.
- Where `discount` was missing but quantity, unit_price, and sales were all present and consistent, a 0 discount was assumed rather than dropping the record.

## 5. Records Removed

- **20 rows removed**: exact duplicate rows (100% identical across all 21 original columns). Removing these does not lose any unique information since the retained copy carries identical data.
- **0 rows removed** for any other reason. No conflicting duplicates, invalid dates, or invalid discounts were deleted - all are flagged and retained per the "do not delete silently" requirement.

## 6. Records Flagged

Out of 912 records remaining after exact-duplicate removal:

- **756 Clean** - no issues detected.
- **44 Warning** - usable but contain an imputed/filled value (missing region, ship_mode, or discount).
- **112 Invalid** - contain at least one of: ship-before-order date, negative/above-range discount, sales or profit calculation mismatch, or duplicate order_id conflict. These are retained in `cleaned_orders.xlsx` with `data_quality_flag = "Invalid"` for manual review and are excluded from headline "Clean" totals but not deleted.

## 7. Limitations of This Cleaning Process

- Text standardization to Title Case is a best-effort canonicalization; it would not catch a misspelling that isn't simply a casing/spacing variant (e.g. a genuinely different name spelling was not specifically searched for beyond the casing/spacing patterns observed).
- The 30% discount ceiling is an assumption based on observed data patterns, not a confirmed company policy; if the actual policy allows higher discounts for specific promotions, some flagged records may in fact be valid.
- Conflicting duplicate order_id rows were flagged rather than resolved, so any business totals that include these records still carry the ambiguity until a human reviewer determines the correct version.
- Shipping delay, month, and year calculations rely on the parsed date values; if a date was genuinely entered in a fifth, unanticipated format it would have shown up as unparseable - none were found in this dataset, but this is a residual risk if new data is appended later in an unfamiliar format.
