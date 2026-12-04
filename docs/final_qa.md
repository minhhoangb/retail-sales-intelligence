# Final verification — 3 November 2026

## Completed checks

| Item | Result |
|---|---|
| Notebook 01 | Rerun on a copy with a clean Jupyter kernel: 65 code cells, 0 errors, 11 PNG chart outputs |
| Notebook 02 after corrections | Rerun with a clean Jupyter kernel: 9 code cells, 0 errors, new figure outputs and coefficient table |
| CSV regeneration | 9,993 rows × 21 columns, 5,009 orders; regenerated file identical to the existing CSV; raw source unchanged |
| Train/Test | GroupShuffleSplit by Order ID; assertion verifies no overlapping orders between the two sets |
| OLS regression | MAE USD 216.54; RMSE USD 502.05; R² 0.3131 |
| Log regression | MAE USD 165.31; RMSE USD 520.44; log R² 0.5701. Better MAE but worse RMSE than OLS |
| Reference categories | Sub-Category: Accessories; Region: Central; Segment: Consumer; Ship Mode: First Class |
| Power BI command-line checks | Opened PBIP, performed Full Refresh through TOM; exported DAX with export_kpi_results.ps1; Decimal comparison: 66/66 PASS; both DIVIDE checks PASS |
| Display checks | Inspected all 3 pages and Model view directly; selecting 2017 on the product page showed 1,687 orders, clearing the selection restored 5,009 orders |
| Submission file | pbix/RetailSales.pbix saved through Desktop and reopened in a separate process; refreshed through TOM and verified 66/66 KPIs on its own engine; ZIP has no corrupt entries |
| Evidence screenshots | screenshots/01_overview.png, 02_products_regions.png, 03_discounts.png, 04_model.png; genuine Desktop captures, which may include desktop overlays outside the report |
| EDA milestone | First 4 PNGs extracted unchanged from executed notebook 01 outputs into milestones/eda/ |

Notebook environment: Python 3.14.7, using libraries installed on the machine. Power BI Desktop: 2.159.1231.0. Command-line verification was prioritized; computer use was used to Save as PBIX and inspect the display.

## Corrections made

- Aligned simple-regression R² (0.0473), coefficients for Copiers (+2,035.40), Machines (+1,392.03), Quantity (+57.47), and mean residual (+USD 6.55).
- Corrected the baseline category to Accessories; printed reference categories directly from the encoder.
- Removed Category from the variable table because the code does not use it; accurately documented the linear Order_Month limitation.
- Removed axis limits that hid some outliers in the regression charts.
- Reported the log model's full MAE/RMSE trade-off; avoided directly comparing R² values calculated in different spaces.
- Reframed conclusions about list prices/inventory as unverified limitations; updated the declaration of Codex assistance with the regression review.

## File checksums

- Raw SHA-256: `58fb59c63089e564d835e4aabe19d371757de1137a5bf1888243ae386c4b7a97`
- Clean SHA-256: `c4369518b088d54f0fb192e891f6c7d1b1d530721aa411df22f9f0754384973c`
- PBIX SHA-256: `21a566a50c1b3ce7c061d6368ea85f2e80aace920db7de624a853b7bc055f4a9`

The PBIX hash was recorded when QA was finalized; saving again through Desktop may change the hash even when the figures remain unchanged.

## Team confirmation still required

- Run and read the clean file on another member's machine (P3.7, P6.2).
- Obtain confirmation from the member receiving the handover (P6.5).
- Have another member state the dashboard's message after viewing it for 10 seconds.
- Rehearse the 8–10-minute presentation and check each member's AI declaration.

Do not mark these complete without the corresponding confirmations. Changes have not been committed or pushed.

## English translation — 4 December 2026

The editable project documentation, notebooks and PBIP report/model source have been translated into English. The checks dated 3 November above describe the previous version; they do not establish Desktop validation of the English translation.

Power BI Desktop is unavailable in the translation environment. The native `pbix/RetailSales.pbix` and `screenshots/` captures remain historical artifacts from before translation. Regenerate them from the translated PBIP and repeat Desktop display, refresh and native-engine KPI checks before treating them as English submission evidence. See [the export workflow](../pbix/README.md#export-the-submission).

### Translation verification results

- Executed all 65 EDA code cells and all 9 regression code cells successfully using direct IPython execution with the Matplotlib inline backend. A separate Jupyter kernel did not respond in this environment; these results do not claim a fresh-kernel Jupyter Run All test.
- Regenerated 11 EDA PNG outputs and the regression diagnostics PNG, including English titles, axes and legends; visually inspected the figures. Regenerated the first four EDA milestone images from those outputs.
- Preserved notebook cell counts, types and executable structure, allowing translated text and two derived aggregation display-label keywords. Notebook JSON passes nbformat validation.
- Raw CSV SHA-256 remains `58fb59c63089e564d835e4aabe19d371757de1137a5bf1888243ae386c4b7a97`; cleaned CSV SHA-256 remains `c4369518b088d54f0fb192e891f6c7d1b1d530721aa411df22f9f0754384973c`.
- CSV comparison against the existing saved Power BI KPI snapshot passed 66/66 checks across six contexts. This is a comparison with saved results, rather than a new live Power BI engine run.
- Power BI JSON parses successfully; only descriptive text changed. Formulas, queries, filters and layout are preserved.
- Language scan found no remaining Vietnamese prose in tracked editable text or notebook textual outputs, excluding preserved personal names.
