# SWYNEX-Build-Management-KPI-Dashboard

Data Analyst Internship, simulated retail profitability project. All data is **synthetic practice data**. No credentials, real customers or production systems are involved.

## 1. Project overview

An interactive Power BI dashboard that monitors sales, profitability and returns for a fictional retailer, with month and region filters. The KPIs are reconciled against an independent recalculation from the raw data, and the checks are recorded in a validation workbook.

**Objectives**
- Build an interactive management KPI dashboard.
- Track Net Sales, Gross Profit, Margin % and Return Rate.
- Analyse the monthly sales trend.
- Compare profitability across product categories and regions.
- Filter by month and region.
- Reconcile dashboard KPIs and record validation evidence.

## 2. Tools

- Microsoft Power BI Desktop (dashboard), Power Query (load and typing), DAX (measures)
- Microsoft Excel (reconciliation and validation workbook)
- Python (pandas, openpyxl), used only to rebuild expected values from the raw file and to read the measures and table out of the `.pbix` for comparison

## 3. Dataset

`retail-sales-raw.csv`: 525 records, 8 fields.

| Column | Description |
|---|---|
| order_id | Order identifier (text) |
| date | Transaction date (ISO) |
| region | Sales region (East, North, South, West) |
| category | Product category (Accessories, Electronics, Home, Office) |
| quantity | Units sold |
| unit_price | Selling price per unit |
| unit_cost | Cost per unit |
| returned | Return indicator (1 = returned, 0 = kept) |

## 4. Original-to-output workflow

| Step | Rule | Rows removed | Rows left |
|---|---|---|---|
| 0 | Raw file as supplied (500 unique `order_id`) | | 525 |
| 1 | Remove exact duplicate rows (`order_id` is the key) | 25 | 500 |
| 2 | Drop rows with an invalid date (`invalid-date`) | 10 | 490 |
| 3 | Drop rows with a blank `unit_price` | 7 | 483 |
| 4 | Trim spaces and fix case in `category` (for example `home ` to `Home`) | 0 | 483 |

ORD-0086 has both a bad date and a blank price. It is counted once, in step 2. The cleaned result is `Retail_sales_clean.csv` (483 rows). Power BI then adds `Month Name`, `Revenue` (quantity x unit_price) and `Total_cost` (quantity x unit_cost).

The step-by-step table is on the `Cleaning_Log` sheet of the validation workbook.

## 5. Dashboard contents

**KPI cards:** Total Orders, Net Sales, Gross Profit, Margin %, Return Rate.

**Visuals**
- Monthly Net Sales trend: line chart
- Net Sales by category: bar chart
- Gross Profit by category: column chart
- Margin % by category: column chart
- Net Sales by region: pie chart

**Filters:** region slicer, month slicer. Selecting a value filters all visuals.

## 6. KPI definitions

| KPI | Calculation |
|---|---|
| Net Sales | Sum of quantity x unit_price for transactions with `returned = 0` |
| Net Cost | Sum of quantity x unit_cost for transactions with `returned = 0` |
| Gross Profit | Net Sales - Net Cost |
| Margin % | Gross Profit / Net Sales |
| Return Rate % | Transactions with `returned = 1` / all transactions |
| Total Orders | Distinct count of `order_id` |

## 7. Validation and reconciliation

Workbook: `Dashboard Validation.xlsx`. Test log: `validation-template-completed.csv`.

"Expected" values are rebuilt independently from the raw CSV with Excel formulas on the cleaned data. "Actual" values are the dashboard's own DAX measures evaluated on the table stored inside the `.pbix`.

**Results**

| Check | Result |
|---|---|
| Net Sales by filter: All, 4 regions, 5 months, 20 region x month combinations (30 checks) | 30 pass |
| All KPIs by filter: All, regions, months (50 checks) | 50 pass |
| West + March, calculated by hand from the listed rows (7 lines) | 7 pass |

**Totals with no filter:** Net Sales 699,180.00; Gross Profit 244,662.88; Margin 34.99%; Return Rate 8.07%; 483 orders; dates 2026-01-01 to 2026-05-30.

**Required test cases**

| ID | Scenario | Result |
|---|---|---|
| T01 (T01a-d) | Normal input: no filter, region, month, region + month, hand-calculated subset | Pass |
| T02 | Missing or empty input: blank `unit_price` and invalid dates are excluded | Pass |
| T03 | Constraint violations: duplicate rows, bad dates, category whitespace and case | Pass |


## 8. Assumptions

- Returned transactions are excluded from Net Sales and Net Cost.
- Return Rate uses the total transaction count, not value.
- Rows missing a date or unit price are excluded, not estimated.
- The cleaned dataset is the single source for dashboard calculations.
- Values are practice currency. The data dictionary does not name a currency. Add the Rupee (₹) label only once it is shown on the dashboard.

## 9. Limitations and open items

- Fictional practice data. Not connected to live business systems.
- Dashboard accuracy depends on the supplied data. Excluded rows mean the totals are a lower bound (the 10 invalid-date orders alone hold 19,360 of net sales where the price is known).
- **Open (T05):** add min and max date cards and a subtitle such as "Net Sales excludes returned orders; currency in Rs, fictional data".
- **Open (T02a):** test the empty-filter state and Clear selections in Power BI Desktop, then save a screenshot.
- "Actual" values come from the data model, not from reading the rendered visuals. Screenshots of the cards with filters applied (All, West, West + March) would complete the evidence.
- The validation workbook reconciles to an independent rebuild from the raw data. Add Task 02 figures to `Dashboard_Validation` if they define KPIs differently.

## 10. How to reproduce

1. Open `Build_Management_KPI_Dashboard.pbix` in Power BI Desktop.
2. Home > Transform data > `Retail_sales_clean` > Source: point it at your copy of `Retail_sales_clean.csv`. The saved file holds a personal local path, so change it to a generic location before sharing.
3. Refresh. Compare the cards with the "All" rows on `KPI_Reconciliation`.
4. Pick region and month values and compare with the matching rows in `Dashboard_Validation` and `KPI_Reconciliation`.
5. To re-clean from raw, apply the steps in section 4 to `retail-sales-raw.csv`.

## 11. Project deliverables

- `Build_Management_KPI_Dashboard.pbix`: dashboard
- `Dashboard Validation.xlsx`: reconciliation and validation workbook
- `validation-template-completed.csv`: test log (T01 to T03)
- `retail-sales-raw.csv` (original), `Retail_sales_clean.csv` (cleaned), `data-dictionary.csv`
- Dashboard screenshots (add before submitting)
- `README.md`

## 12. Conclusion

This project demonstrates the use of Power BI, Power Query, and DAX to transform retail transaction data into an interactive management dashboard that supports business performance monitoring and profitability analysis.
