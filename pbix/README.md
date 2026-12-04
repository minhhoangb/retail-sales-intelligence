# Retail Sales Intelligence Dashboard

Open `RetailSales.pbip` in Power BI Desktop. This project contains an import model, a Calendar table and three dashboard pages. The previously validated version was refreshed from the cleaned file with 9,993 rows and 5,009 orders. The project source uses a text format for Git review. The submission [RetailSales.pbix](RetailSales.pbix) was previously saved from Desktop, reopened and refreshed successfully; its own engine passed 66/66 KPI comparisons. See the [QA record](../docs/final_qa.md).

> **English translation status (2026-12-04):** The PBIP report labels, page names and semantic-model descriptions are now in English. `RetailSales.pbix` and the images in `screenshots/` are historical exports from before this translation. Power BI Desktop is unavailable in the current environment, so these exports have not been regenerated or visually verified in English. Open the PBIP and follow the submission export steps below to update them. The previous Desktop QA results describe the earlier export.

## Open on another computer

1. Open RetailSales.pbip (or RetailSales.Report/definition.pbir).
2. Go to Transform data → Edit parameters and change `ProjectRoot` to the repository folder on that computer. Its current value is `D:\DHV301\retail-sales-intelligence`.
3. Refresh. The source must remain `data_cleaned/superstore_clean.csv`, UTF-8 BOM, dates yyyy-MM-dd; keep Postal Code as text. Do not replace it with the raw CSV.
4. With all filters cleared, Total Orders must be 5,009. Calendar filters Sales by Order Date.

## Validate KPIs from the command line

Open and refresh the project in Desktop first, then run from the repository root:

```powershell
pwsh -NoProfile -File pbix/export_kpi_results.ps1
python pbix/validate_kpis.py --actual docs/kpi_powerbi_actual.json
```

The PowerShell script only reads the local engine and writes results to docs; it does not change the model, control the interface or download dependencies. The Python script independently calculates the CSV baseline using Decimal. The previous validation passed 66/66 checks across six contexts, including engine checks for division by zero. See docs/kpi_dax_notes.md.

## Export the submission

1. Check all three pages and slicer interactions; clear filters before saving the overview.
2. File → Save as → Power BI Desktop (*.pbix), saving `pbix/RetailSales.pbix`. Power BI Desktop supports converting PBIP to PBIX through Save as; Microsoft does not support a command-line conversion workflow.
3. Reopen the PBIX, refresh and check that Total Orders is 5,009.
4. Capture Model view and the three pages in screenshots/, using the version connected to cleaned data. Existing files are 01_overview.png, 02_products_regions.png, 03_discounts.png and 04_model.png; replace them with new captures after validating the English version.
5. Ask another team member to identify the key message after viewing for 10 seconds; mark the DoD fully complete only after passing this step.

The three pages are Overview (monthly sales trends, annual profit and order count), Products and Markets (Category, Sub-Category, Region and Segment), and Discounts and Profit (observed associations; no causal conclusions).

Measure descriptions and formulas, AOV under product-group filters, previous-period BLANK rules and DoD status are documented in docs/kpi_dax_notes.md.
