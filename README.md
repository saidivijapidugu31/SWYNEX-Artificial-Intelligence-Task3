# Retail Management KPI Dashboard – Task 03

## Deliverables
- `outputs/dashboard.html` – self-contained interactive dashboard. Open in a modern browser; no internet connection or server is required.
- `outputs/retail_kpi_dashboard.xlsx` – Excel workbook with KPI summary, monthly trend, category profitability, regional summary, row-level cleaned data, reconciliation, and validation.
- `outputs/retail_sales_cleaned.csv` – cleaned/annotated data while retaining all source rows.
- `outputs/kpi_reconciliation.csv` – filtered KPI totals for All/region and All/month combinations.
- `evidence/validation_results.csv` – expected vs observed validation evidence.
- `input_originals/` – original uploaded practice inputs and task reference documents.

## Tools and setup
Built with Python (pandas, NumPy, openpyxl) to prepare the output files; the interactive HTML dashboard uses embedded JavaScript and CSS. To view the dashboard, open `outputs/dashboard.html` in Chrome, Edge, or Firefox. Excel output can be opened in Microsoft Excel or a compatible spreadsheet application.

## Input and data dictionary
The supplied `retail-sales-raw.csv` practice dataset contains 525 records and 8 fields: `order_id`, `date`, `region`, `category`, `quantity`, `unit_price`, `unit_cost`, `returned`. The data dictionary describes region/category as fictional practice values and prices/costs as numeric values. All data is treated as synthetic practice data.

## KPI definitions and assumptions
- **Net sales:** sum of quantity × unit price for rows with a valid date, a non-missing unit price, and `returned = 0`.
- **Gross profit:** sum of quantity × (unit price − unit cost) for the same financially eligible rows.
- **Margin %:** gross profit ÷ net sales × 100; shown as 0% if net sales are zero.
- **Return rate:** returned rows ÷ all rows with a valid date × 100. A returned row is counted as a return and excluded from sales/profit.
- **Date range:** earliest and latest parseable transaction dates after applying filters.
- Region and category text is trimmed and title-cased for consistent grouping. Original raw values remain in `input_originals/`.
- Rows with invalid dates remain in the cleaned file but are excluded from month-based KPI calculations.
- Rows with missing unit prices remain in the cleaned file and are excluded from sales/profit calculations.
- Repeated `order_id` values are not deduplicated because the source does not specify whether rows represent line items or duplicate transactions.
- Currency is not identified in the supplied data dictionary; figures are shown as numeric dataset units, not assigned an invented currency symbol.

## Data quality
- Source rows: 525
- Valid dates: 513
- Invalid dates: 12
- Missing unit prices: 10
- Financially eligible non-returned rows: 464
- Returned rows with valid dates: 40

## Reconciliation
The workbook and CSV reconcile dashboard KPI calculations back to the supplied source rows, including region/month combinations. The learning guide asks for comparison with Task 02, but no Task 02 result file or reference totals were among the supplied files. That external comparison is therefore explicitly pending and has not been fabricated.

## Validation
Four validation cases are recorded in `evidence/validation_results.csv`: normal input, empty filter/no-data, invalid dates/missing prices, and an independent manual calculation for the North region. Observed values are included; see the evidence file.

## Original-to-output workflow
1. Preserve the supplied raw CSV and data dictionary in `input_originals/`.
2. Parse dates and standardize region/category labels.
3. Retain all source records and add validity/eligibility flags.
4. Calculate KPI measures using the documented definitions.
5. Generate filtered reconciliation, dashboard views, Excel workbook, and validation evidence.
6. Review `evidence/validation_results.csv` and the Task 03 submission checklist before submission.

## Limitations
- The dataset does not specify a currency.
- Task 02 comparison totals were not supplied.
- The source includes invalid date values, missing unit prices, and repeated order IDs; handling is documented above.
- This is a fictional training case, not a real client engagement.
