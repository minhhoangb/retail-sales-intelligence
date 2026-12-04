# KPIs and DAX for Retail Sales Intelligence

Source: `data_cleaned/superstore_clean.csv`, UTF-8 BOM, 9,993 rows, 21 columns, 5,009 orders. The analysis uses historical data from 2014–2017, in USD. Each row is one line item in an order.

## Model and data source

- `Sales`: imports 21 columns from the clean CSV; dates parsed as yyyy-mm-dd using en-US; Postal Code is text.
- `Calendar`: complete calendar from 1 January 2014 to 31 December 2017, with unique Date, Year and Month (yyyy-MM). Marked as a date table using dataCategory Time and the Date key.
- Active relationship Calendar[Date] (1) → Sales[Order Date] (*), with single-direction filtering from the calendar to transactions. Time slicers use Calendar rather than dates directly from Sales.
- `ProjectRoot` is the repository directory parameter; change it in Transform data → Edit parameters when moving to another machine, then Refresh.
- The clean file has one duplicate row removed following Hưng's decision; do not reprocess the data automatically. Do not switch the source back to raw.

## Measures

### Total Sales

Total sales in the current filter context.

```dax
Total Sales =
SUM ( Sales[Sales] )
```

Format: `$#,0.00;($#,0.00);$0.00`. Test: compare with an independent CSV calculation in each context in the table below.

### Total Profit

Total profit, retaining loss-making transactions.

```dax
Total Profit =
SUM ( Sales[Profit] )
```

Format: `$#,0.00;($#,0.00);$0.00`. Test: compare with an independent CSV calculation in each context in the table below.

### Total Orders

Number of distinct Order IDs in the filter context; one order can contain multiple line items.

```dax
Total Orders =
DISTINCTCOUNT ( Sales[Order ID] )
```

Format: `#,0`. Test: compare with an independent CSV calculation in each context in the table below.

### Total Quantity

Total quantity of products sold.

```dax
Total Quantity =
SUM ( Sales[Quantity] )
```

Format: `#,0`. Test: compare with an independent CSV calculation in each context in the table below.

### Line Items

Number of line-item rows; this is not the number of orders.

```dax
Line Items =
COUNTROWS ( Sales )
```

Format: `#,0`. Test: compare with an independent CSV calculation in each context in the table below.

### Profit Margin

Profit margin = total profit / total sales; do not average row-level margins.

```dax
Profit Margin =
DIVIDE ( [Total Profit], [Total Sales] )
```

Format: `0.00%;(0.00%);0.00%`. Test: compare with an independent CSV calculation in each context in the table below.

### Average Order Value

Sales from the filtered line items / number of orders containing those items; this does not include the rest of the basket outside the filter.

```dax
Average Order Value =
DIVIDE ( [Total Sales], [Total Orders] )
```

Format: `$#,0.00;($#,0.00);$0.00`. Test: compare with an independent CSV calculation in each context in the table below.

### Loss Lines

Number of line items with negative profit; returns 0 when there are no loss-making rows.

```dax
Loss Lines =
COALESCE ( COUNTROWS ( FILTER ( Sales, Sales[Profit] < 0 ) ), 0 )
```

Format: `#,0`. Test: compare with an independent CSV calculation in each context in the table below.

### Loss Line Rate

Proportion of loss-making line items; this is not the proportion of loss-making orders.

```dax
Loss Line Rate =
DIVIDE ( [Loss Lines], [Line Items] )
```

Format: `0.00%;(0.00%);0.00%`. Test: compare with an independent CSV calculation in each context in the table below.

### Sales Previous Year

Sales for the same period in the previous year; returns a result only when exactly one year or one month is selected. Returns BLANK when history is unavailable or multiple years are selected.

```dax
Sales Previous Year =
IF ( HASONEVALUE ( 'Calendar'[Year] ), CALCULATE ( [Total Sales], DATEADD ( 'Calendar'[Date], -1, YEAR ) ) )
```

Format: `$#,0.00;($#,0.00);$0.00`. Test: compare with an independent CSV calculation in each context in the table below.

### Sales YoY %

Year-over-year sales growth; BLANK when the current/prior period lacks data or the denominator is 0.

```dax
Sales YoY % =
VAR PriorSales = [Sales Previous Year]
VAR CurrentSales = [Total Sales]
RETURN IF ( ISBLANK ( CurrentSales ) || ISBLANK ( PriorSales ), BLANK (), DIVIDE ( CurrentSales - PriorSales, PriorSales ) )
```

Format: `0.00%;(0.00%);0.00%`. Test: compare with an independent CSV calculation in each context in the table below.

## Checks across filter contexts

On 3 November 2026, all 11 measures were rerun on Power BI Desktop 2.159.1231.0's local Analysis Services engine after a TOM Refresh from the clean CSV. The PBIX was reopened and verified on the submission file's own engine. Result: **66/66 PASS** across 6 contexts; separate checks that `DIVIDE(100, 0)` returns BLANK and `DIVIDE(0, 100)` returns 0 also PASS.

- [Actual DAX results](kpi_powerbi_actual.json)
- [Comparison of 66 results, differences and statuses](kpi_validation.csv)
- [Rerunnable DAX query](../pbix/validate_kpis.dax)

The table below uses rounded display values; the CSV comparison uses unrounded numbers.

| Measure | All data | 2017 + West + Technology | Result |
|---|---:|---:|---|
| Total Sales | 2,296,919.4883 | 95,959.1480 | PASS |
| Total Profit | 286,409.0805 | 18,983.8038 | PASS |
| Total Orders | 5,009 | 177 | PASS |
| Total Quantity | 37,871 | 851 | PASS |
| Line Items | 9,993 | 213 | PASS |
| Profit Margin | 12.4693% | 19.7832% | PASS |
| Average Order Value | 458.5585 | 542.1421 | PASS |
| Loss Lines | 1,870 | 16 | PASS |
| Loss Line Rate | 18.7131% | 7.5117% | PASS |
| Sales Previous Year | BLANK | 65,981.1790 | PASS |
| Sales YoY % | BLANK | 45.4341% | PASS |

Additional contexts: all of 2017; 2014-01 without a prior period (Previous Year/YoY both BLANK); 2015-01 with a prior period; a nonexistent region (SUM, DISTINCTCOUNT, ratios and YoY all BLANK, Loss Lines = 0). All these values were compared on the actual engine.

Tolerances: currency ≤ USD 0.01; ratios ≤ 1e-8; counts match exactly. The comparison program uses the Python standard library (`csv`, `decimal`) and does not call DAX to calculate expected results.

Rerun from the repository root after opening the project and refreshing in Power BI:

```powershell
pwsh -NoProfile -File pbix/export_kpi_results.ps1
python pbix/validate_kpis.py --actual docs/kpi_powerbi_actual.json
```

Running only `python pbix/validate_kpis.py` returns the validation table to Pending native DAX because only expected calculations are then available. To revalidate saved results without opening Desktop, use the command with `--actual`; those results reflect the saved Desktop run, rather than the model currently open.

When filtering Category/Region/Segment, AOV is sales from retained rows divided by the number of orders containing those rows. Summing order counts across product groups can exceed the overall order count because an order can appear in multiple groups. Do not add ratios or order counts across groups.

## Dashboard

Three pages, each with 7 visuals including the title and 2 slicers: Overview (Q1), Products and Markets (Q2–Q3), Discounts and Profit (Q4). Tables and charts reflect the same context; the eraser button on a slicer clears its filter. To compare years, select one year or clear the filter. Monthly charts use Month yyyy-MM to avoid merging the same month across different years.

## Definition of Done status

The dashboard's technical work is complete; the message test with another member remains outstanding before the full DoD can be confirmed.

| Criterion | Status and evidence |
|---|---|
| Clean source, error-free Refresh | Passed: refreshed PBIP, exported RetailSales.pbix, reopened and refreshed PBIX; 9,993 rows, 5,009 orders |
| At least 5 measures, including 2 beyond SUM/COUNT | Passed: 11 measures, including AOV, Profit Margin, Loss Line Rate, Previous Year and YoY |
| 5,009 orders; ratios recalculate correctly under filters | Passed: actual DAX matches CSV calculations in 6 contexts |
| Missing prior period / denominator of 0 | Passed: 2014-01 and DIVIDE edge cases checked on the engine |
| Title, intended users, prominent KPIs, few visuals | Inspected all 3 pages in Desktop, each with 7 visuals including 2 slicers and a title; selected/cleared 2017, with KPIs and charts updating correctly |
| Consistent colors, labels and formats | Reviewed all 3 pages; titles and KPIs display fully, tables/charts scroll where documented |
| Another person states the message within 10 seconds | Not performed; requires another team member |
| Each measure has a definition and test notes | Passed: 11 definitions/formulas and comparison table above |
| Screenshots from the version using clean data | Passed: screenshots/01_overview.png, 02_products_regions.png, 03_discounts.png and 04_model.png, captured directly from Desktop using the clean CSV |

Current role allocation is in role_allocation.md. The 10-second message test, execution on another member's machine, handover receipt and presentation rehearsal have not been confirmed; these require team confirmation. The AI declaration now includes Codex's regression review assistance; individual members' declarations have not been confirmed on their behalf.

## Technical documentation

- [Power BI projects and saving as PBIX](https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-overview)
- [DATEADD](https://learn.microsoft.com/en-us/dax/dateadd-function-dax)
- [DIVIDE](https://learn.microsoft.com/en-us/dax/divide-function-dax)
