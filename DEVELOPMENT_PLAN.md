# DEVELOPMENT_PLAN — DHV301 Retail Sales Intelligence (Data Cleaning & EDA scope)

Scope owner: **Hưng** (D1–D8 cleaning, D9–D14 EDA, preparation of handover data).
Outside this scope: building the linear regression model (Hiếu's responsibility) and the Power BI dashboard (Hoàng's responsibility).

Status of each task: `Pending` / `In Progress` / `Completed`.
A task moves to `Completed` only when it **has been verified** against the corresponding validation criteria (do not mark it complete without actually running it).

---

## 0. Directory structure decision (finalized before coding)

The assignment requires `notebooks/01_data_cleaning_eda.ipynb` (`notebooks/`, plural). The original repository contained `notebook/01_data_preparation_eda.ipynb` (`notebook/`, singular) — an **empty stub with `TODO` in every cell** — alongside Hiếu's `notebook/02_linear_regression.ipynb`.

**Decision (implemented): use `notebooks/01_data_cleaning_eda.ipynb` as the main notebook; delete the stub `notebook/01_data_preparation_eda.ipynb`.**

Reasons:
- **Match the assignment exactly:** it requires `notebooks/01_data_cleaning_eda.ipynb`.
- **Avoid duplicate notebooks:** the old stub contained only `TODO`, with no executable content. Keeping it would cause confusion about who completed which part.
- **`README.md` already points to `notebooks/`** — deleting the stub therefore makes the structure consistent with the documentation without creating extra corrections.
- **Do not modify `notebooks/02_linear_regression.ipynb`** (Hiếu's part; previously in `notebook/`) — it reads `data_cleaned/superstore_clean.csv` and is therefore completely unaffected.

Additional location: `reports/eda_insights.md` (a text summary of insights for comparison with notebook 01) — *see section 2.2 below*.

---

## 1. Initial inspection results (completed; see Phase 1)

Read the entire repository and profiled the data without modifying any files (the original file `data_raw/Sample - Superstore.csv` **was not changed**).

| Item | Result |
|---|---|
| Size | 9,994 rows × 21 columns (matches the assignment) |
| Encoding | cp1252; reading with `encoding="cp1252"` works |
| Missing values | 0 across all 21 columns; 0 rows with any missing value |
| Fully duplicate rows | 0 |
| Duplicates excluding `Row ID` | **1 pair** (Row ID 3406 & 3407, all fields identical) |
| Duplicate `(Order ID, Product ID)` | 8 pairs — but 7 pairs differ in `Quantity`/`Sales`/`Profit` ⇒ valid split line items, **keep unchanged** |
| `Postal Code` | 438 rows have 4 digits (as stated in the assignment) **+ 11 rows with `05408` (Burlington, Vermont) lose the leading zero when read as int** ⇒ 449 rows in total lose a leading zero if parsed numerically |
| Dates | `Order Date` 2014-01-03 → 2017-12-30; `Ship Date` up to 2018-01-05; **no rows with Ship < Order**; delay 0–7 days |
| Order count | 5,009 distinct `Order ID` values; data present in 48/48 months (no missing months) |
| `Customer Name` / `Customer ID` | 793 names ↔ 793 IDs, a 1–1 mapping, no name linked to multiple IDs |
| Other anomalies | Inconsistent `Order ID` prefixes `CA-` (8,308) vs `US-` (1,686); 7 rows have an `Order ID` year different from the `Order Date` year (all 2016-12-31 → `Order ID` 2017); 16 rows have extra whitespace in `Product Name`; 16 product names are shared by multiple `Product ID` values |
| Negative `Profit` | 1,871 rows (18.7%), across 1,318 orders → **keep unchanged**, do not automatically delete |

---

## PHASE 1 — Project inspection

| ID | Task | Files created/modified | Implementation | Expected output | Validation | Dependencies | Status |
|---|---|---|---|---|---|---|---|
| P1.1 | Read & inventory the repository structure | — (read-only) | `Get-ChildItem`, read README/docs/notebooks | Current-state table (section 1 above) | No files modified; clean `git status` (except existing untracked files) | — | **Completed** |
| P1.2 | Profile the original data without writing files | Temporary script deleted after execution | pandas read cp1252 | Inspection figures in section 1 | Unchanged `git status`; unchanged original file hash | P1.1 | **Completed** |
| P1.3 | Finalize the output directory structure | `DEVELOPMENT_PLAN.md` | Keep `notebook/`, add `reports/` | Section 0 + directory tree | Consistent with README | P1.1 | **Completed** |
| P1.4 | Finalize cleaned-file handover conventions | `docs/data_dictionary.md` (conventions section) | Text | utf-8-sig, `yyyy-mm-dd`, retain column names | Matches conventions agreed with Hiếu and Hoàng | P1.1 | **Completed** |

---

## PHASE 2 — Data cleaning (D1–D8)

| ID | Task | Files created/modified | Implementation | Expected output | Validation | Dependencies | Status |
|---|---|---|---|---|---|---|---|
| P2.1 | **D1** Load the original file with cp1252 encoding, without modifying it | `notebook/01_data_preparation_eda.ipynb` (Section 1) | `pd.read_csv(RAW_PATH, encoding="cp1252", dtype={"Postal Code": str})` | `raw.shape == (9994, 21)`; print `raw.head()` | Matching shape; empty `git diff` for `data_raw/` | P1.3 | **Completed** |
| P2.2 | **D2** Initial checks | Same notebook (Section 2) | Print dtypes, `isna().sum()`, `duplicated()`, `value_counts()` for categorical variables, `describe()` for numeric variables, `Postal Code` lengths, IQR outlier statistics | 1–2 inspection tables + comments | Every figure matches section 1 | P2.1 | **Completed** |
| P2.3 | **D3** Convert `Order Date`, `Ship Date` to datetime | Same notebook (Section 3) | `pd.to_datetime(..., format="%m/%d/%Y", errors="coerce")` | 0 `NaT`; correct min/max | `isna().sum() == 0`; `Ship Date >= Order Date` throughout | P2.1 | **Completed** |
| P2.4 | **D4** Restore `Postal Code` to 5 characters | Same notebook (Section 3) + `docs/data_dictionary.md` | Keep `Postal Code` as **string**; for 4-character tokens: `zip = "0" + token`; for `05408`: retain `"05408"` | 100% of postal codes have 5 characters | 438 rows with 4 characters → "0"+token; 11 rows with `05408` unchanged; **no** collisions with existing 5-character codes (check `0 clash`); each `(City, State)` has only 1 code; all 6 states (MA, NJ, CT, RI, NH, ME) have postal codes beginning with 0 | P2.3 | **Completed** |
| P2.5 | **D5** Handle duplicates & negative `Profit` | Same notebook (Section 3) | Print the duplicate pair excluding `Row ID`; verify the other 7 `(Order ID, Product ID)` pairs are valid split line items; **delete exactly 1 row** (keep Row ID 3406) | `9994 − 1 = 9993` rows | Print the `row_ban_bo` column (reason label); **do not** delete rows with `Profit < 0`; deleted row count matches the cleaning decision table | P2.1 | **Completed** |
| P2.6 | **D6** Decide how to handle `Customer Name` / `Customer ID` | `docs/privacy_note.md` | Replace **both `Customer Name` and `Customer ID`** with the same set of stable pseudonyms `CUST-001…` (retain 21 columns); document the 1–1 mapping of 793 customers | Cleaned file contains no real names | Check: `clean["Customer Name"]` no longer matches the original names; customer count remains 793; top-sales customers remain identifiable by code | P2.1 | **Completed** |
| P2.7 | **D7** Export cleaned data | `notebook/01_data_preparation_eda.ipynb` (Section 4) → `data_cleaned/superstore_clean.csv` | `clean.to_csv(CLEAN_PATH, index=False, encoding="utf-8-sig", date_format="%Y-%m-%d")` | CSV file with 9,993 data rows + header, 21 columns with unchanged names | Read back using `encoding="utf-8-sig"`: shape `(9993, 21)`; correct BOM; parseable dates; unchanged `data_raw/` | P2.3–P2.6 | **Completed** |
| P2.8 | **D8** Data dictionary + decision table | `docs/data_dictionary.md` | Table of 21 columns: name, original type, cleaned type, description, example, processing notes; decision table (issue / row count / action / reason) | 21/21 columns described; decision table row counts match actual results | Compare every figure in the table with notebook output | P2.7 | **Completed** |

**Preservation conventions for recipients (Hiếu, Hoàng):** retain all 21 original column names; change only the *types* of `Order Date`/`Ship Date` (→ dates) and `Postal Code` (→ 5-character string). Do not add helper columns without notifying the whole team (any EDA helper columns must be kept outside the handover file or communicated).

---

## PHASE 3 — Data validation

| ID | Task | Files created/modified | Implementation | Expected output | Validation | Dependencies | Status |
|---|---|---|---|---|---|---|---|
| P3.1 | Reconcile row counts | Notebook (Section 4) | Print `len(raw)`, deleted row count, `len(clean)` | `9994 − 1 = 9993` | DoD "original rows − deleted rows = cleaned rows" printed in the notebook | P2.7 | **Completed** |
| P3.2 | Check data types & dates | Notebook (Section 4) | `assert` / print `dtypes` | 2 date columns are datetime; `Postal Code` is str | No `NaT`; no `Ship Date < Order Date` | P3.1 | **Completed** |
| P3.3 | Check postal code integrity | Notebook (Section 4) | Postal code `len`; check for 5 characters; no code collisions after restoration | 100% have length 5 | Compare code sets before/after | P3.1 | **Completed** |
| P3.4 | Check for unintended data loss | Notebook (Section 4) | Compare total `Sales`/`Profit` before–after (difference solely due to 1 deleted row) | Difference = values of exactly row 3407 | Total `Sales` decreases by exactly 281.372 and total `Profit` **increases** by exactly 12.0588 (because the deleted row has negative `Profit`) | P3.1 | **Completed** |
| P3.5 | Check that negative `Profit` is retained | Notebook (Section 4) | Recount rows with `Profit < 0` | 1,870 rows remain in the cleaned file (down by 1 because the deleted duplicate has negative `Profit`) | State explicitly in the decision table: 1,870 + 1 deleted row = 1,871 | P3.1 | **Completed** |
| P3.6 | Check that the original file is unchanged | Shell | `git diff --stat data_raw/`, file hash | No changes | Empty output | P3.1 | **Completed** |
| P3.7 | Restart & Run All on another computer | Notebook 01 | Hand over to Hiếu/Hoàng to rerun | Clean run, no errors | No error warnings; regenerated cleaned file is identical | P3.1–P3.6 | **Pending** |

---

## PHASE 4 — EDA (D9–D13)

| ID | Task | Files created/modified | Implementation | Expected output | Validation | Dependencies | Status |
|---|---|---|---|---|---|---|---|
| P4.1 | **D9** Descriptive statistics & distributions | `notebooks/01_data_cleaning_eda.ipynb` (Section 5) | `describe()` + skew/kurtosis for Sales/Profit/Quantity/Discount; quantiles & IQR; histogram + boxplot | Complete statistics table + 2 charts (Figures 1, 2) | Printed output + comments; **confirmed there is no shipping cost column** | P3.7 | **Completed** |
| P4.2 | **D10** Group comparisons | Notebook (Section 6) | Group by `Category`, `Region`, `Segment` (and `Sub-Category`, `Ship Mode`): sales, profit, quantity, `nunique` order count, **AOV = total Sales ÷ orders**, profit margin, % loss-making rows | 5 comparison tables + 3 charts (Figures 3, 4, 5) | **Manually verify AOV** for Technology/4 regions/3 segments — also print line-item `mean(Sales)` for comparison | P4.1 | **Completed** |
| P4.3 | **D11** Discount–Sales, Discount–Profit, Sales–Profit relationships | Notebook (Section 7) | Correlation matrix; `corr()` with outlier impact checks; heatmap; scatter plot colored by Category; regression line; Profit boxplot by Discount | Discount-level table + 3 charts (Figures 6, 7, 8) | Require the wording "association"; **do not** write "causes" | P4.1 | **Completed** |
| P4.4 | **D12** Time trends | Notebook (Section 8) | Aggregate by month/year/quarter: total Sales, total Profit, **`Order ID` nunique** (orders); pivot matching months across years | Complete 48-month series + 2 charts (Figures 9, 10) | **Verify total orders = 5,009**; include a cell printing the comparison "using row counts would inflate the count by ~100%" | P4.1 | **Completed** |
| P4.5 | **D13** Synthesize insights for 4 questions | Notebook (Section 9) | Each question: conclusion + supporting figures + chart + business interpretation + limitations of the claim | 4 complete answer sections + Figure 11 | **11 charts** (exceeding the ≥4 requirement); every figure in the commentary is printed by a code cell | P4.2–P4.4 | **Completed** |

---

## PHASE 5 — Insight documentation

| ID | Task | Files created/modified | Implementation | Expected output | Validation | Dependencies | Status |
|---|---|---|---|---|---|---|---|
| P5.1 | **D8** (remaining work) Data dictionary | `docs/data_dictionary.md` | Table of 21 columns + decision table | 2 complete tables | Every column described; affected row counts match the notebook | P4.5 | **Completed** |
| P5.2 | **D6** (remaining work) Privacy note | `docs/privacy_note.md` | Decisions for `Customer Name`, `Customer ID`, City/State/Postal Code; safe sharing instructions | Decisions + reasons | Specific "how to share" statement; no remaining TODO | P5.1 | **Completed** |
| P5.3 | **D14** Assumptions & limitations | `docs/assumptions_limitations.md` | Assumptions G1–G12, Order Value limitations OV1–OV7, dataset limitations L1–L21, variable limitations, missing-data scenarios, outlier impact, correlation ≠ causation warning, historical rather than forecasting nature | 7 complete sections + conclusion ↔ limitation traceability matrix | No remaining TODO; explicitly states "does not forecast the future"; includes an "INCORRECT wording / CORRECT wording" table | P5.1 | **Completed** |
| P5.4 | Consolidated insight report | `reports/eda_insights.md` | Summary of 4 questions + key figures table | Short report for the presentation | Figures match the notebook | P5.3 | **Completed** |

---

## PHASE 6 — Final testing & handover

| ID | Task | Files created/modified | Implementation | Expected output | Validation | Dependencies | Status |
|---|---|---|---|---|---|---|---|
| P6.1 | Restart & Run All from a clean kernel | Notebook 01 | Clear outputs and rerun everything with `nbconvert --execute --inplace` | Error-free execution | **0 errors, 11 PNG images, 102 cells** — actually executed | P5.4 | **Completed** |
| P6.2 | Check the handover file on another computer | `data_cleaned/superstore_clean.csv` | Another member reads it using `encoding="utf-8-sig"` | Readable, correct shape | No encoding errors when reading | P6.1 | **Pending** |
| P6.3 | Update README | `README.md` | Fill in "Results – EDA", link notebook/docs, remove related TODO | README reflects actual results | No remaining TODO in the EDA section | P6.1 | **Completed** |
| P6.4 | Update role allocation | `docs/role_allocation.md` | Specify Hưng / Hiếu / Hoàng's roles | No TODO in the table | All 3 members, roles, and deliverables included in role_allocation.md | P6.3 | **Completed** |
| P6.5 | Hand over to Hiếu & Hoàng | Group notification + commit | Specify: 9,993 rows, 21 columns, the only change from the original, customer names anonymized | Team receives the information | Team confirms it has read it | P6.2–P6.4 | **Pending** |
| P6.6 | Milestone 2 | `milestones/eda/`, `milestones/validation.txt` | Extract 4 charts from the actual executed output of notebook 01 and save verification results | Milestone evidence | 4 PNGs from the executed notebook; regenerated cleaned data has the same SHA-256 | P6.1 | **Completed** |

---

## Verification update dated 03/11/2026

Both notebooks were rerun on copies using clean Jupyter kernels: 65 + 9 code cells, 0 errors; regenerated CSV has the same SHA-256. The dashboard was exported to PBIX, reopened, refreshed via TOM, and passed 66/66 KPIs on its own engine. See docs/final_qa.md. P3.7/P6.2 remain Pending because execution on another team member's computer has not been confirmed; P6.5 remains Pending because handover receipt has not been confirmed. The risks below are notes from the planning stage.

## 2. Risks to address before implementation

1. **438 vs 449 for `Postal Code`.** The assignment says 438 rows have 4 digits — correct. However, 11 rows with `05408` (Burlington, Vermont) already have a leading zero in the file and lose it when parsed numerically. If only 438 are counted and handled using `zfill(5)`, `05408` becomes `5408` → incorrect. **`Postal Code` must be read as a string from the start.** Agree with the team: restore the 438 rows with 4 characters using `"0" + token`.
2. **No internal reference for checking the 438 codes.** The 51 affected cities have no other 5-digit codes in the dataset for comparison; restoration is based on U.S. postal code rules (all 6 states use codes beginning with 0) + each `(City, State)` has exactly 1 four-digit code. Clearly document that this is a *reasoned inference*, not data recovered from another source.
3. **`Order ID` has 2 inconsistent prefix systems, `CA-`/`US-`,** and 7 rows whose year differs from `Order Date`. Another member would get incorrect results by inferring state/year from `Order ID`. Document this in `assumptions_limitations.md` and alert the team.
4. **Deleting a duplicate affects the figures.** The deleted row has `Sales = 281.372`, `Profit = −12.0588` (a loss-making row). Without a printed reconciliation, other members might question the one-row discrepancy. Include an "original rows − deleted rows = cleaned rows" table.
5. **Reject deletion of negative `Profit`.** The 1,871 loss-making rows are real data; deleting them would distort the discount analysis (the focus of question 4). Keep them and explain why.
6. **`Customer Name` is PII.** Proposed decision: replace **both** columns with stable pseudonyms `CUST-001…` (retaining original `Customer ID` values would allow a join back to real names). Obtain team confirmation before recording this in `docs/privacy_note.md`, because it affects whether other members can still use names in their analyses.
7. **Environment compatibility.** `requirements.txt` requires `pandas>=3.0`; the current computer has pandas 3.0.3 + Python 3.12.10 installed. Other members may be using pandas 1.x/2.x — `dtype="str"` and `df.map` differ. Recheck `requirements.txt` before handover.
8. **Notebook charts.** The ≥4 required charts must have titles, axis labels, comments, and an explanation of the chart choice. Install compatible versions of `matplotlib`/`seaborn` to avoid Vietnamese font issues on Windows.
9. **Do not modify `notebooks/02_linear_regression.ipynb`** (Hiếu's part) or `data_raw/`.

---

## 2.1 Status update — round 1 (D1–D8)

**Completed and verified:** D1, D2, D3, D4, D5, D6, D7, D8 (sections 2 and 3, sections 5.1–5.2, P3.1–P3.6).

| Item | Verification result |
|---|---|
| Cleaned file | `data_cleaned/superstore_clean.csv` — 9,993 rows × 21 columns, `utf-8-sig` (BOM checked), dates in `yyyy-mm-dd` format |
| Row count reconciliation | 9,994 − 1 = 9,993 → **MATCH** (printed in notebook section 6.1) |
| Columns | All 21 original columns, correct names and order, no columns removed/added |
| Data types | 2 date columns = `datetime64`; `Postal Code` = string; total NaN = 0 |
| Postal codes | 100% have 5 characters (9,993/9,993) |
| Negative `Profit` | 1,870 rows remain (1,871 − 1 deleted duplicate row) → **loss-making transactions were not removed** |
| Original file | SHA-256 **unchanged** (`58fb59c6…6c4b7a97`) before and after |
| Notebook | 102 cells (65 code + 37 markdown), clean execution using `nbconvert --execute`, **0 errors** |
| Rerun | Rerun from a clean kernel produced identical results |

**Additional findings during D2** (not anticipated initially):

1. **43 rows have a `Customer ID` with a lowercase prefix** (`Dp-13240`, `Co-12640`, `Dl-13600`) → fully resolved through the pseudonym mechanism in D6.
2. **346 rows have a `Customer Name` that does not follow Title Case** (30 names; mainly surnames with `Mc`/`Mac`/`De`/`La` prefixes, with only 2 genuinely incorrect names such as `Dean percer`) → fully resolved through the pseudonym mechanism in D6.
3. **16 rows have extra trailing whitespace in `Product Name`** → added step 5.5 (`str.strip()`).
4. **11 rows with postal code `05408` (Burlington, Vermont) already have a leading zero in the original file** → used as comparison evidence for D4, demonstrating that the loss of leading zeros is inconsistent within the data source itself.

**Risks addressed during implementation:**

- **pandas 3.0 changes the default string type from `object` to `str`** → filters using `dtype == object` miss string columns (skipping the whitespace-trimming step). Fixed using `select_dtypes(include=["object", "string"])`.
- **`Series.str.islower()` returns `False` for mixed-case strings** such as `"Dp"` → lowercase prefixes went undetected. Fixed by directly comparing `str(x) != str(x).upper()`.

---

## 2.2 Status update — round 2 (D9–D14 EDA)

**Completed and verified:** D9, D10, D11, D12, D13, D14 (notebook sections 5–11, P4.1–P4.5, P5.3, P5.4, P6.1, P6.3).

### Verification results

| Item | Result |
|---|---|
| Notebook | `notebooks/01_data_cleaning_eda.ipynb` — **102 cells** (65 code + 37 markdown), clean execution using `nbconvert --execute --inplace`, **0 errors** |
| 11-section structure | 1. Introduction → 2. Import Libraries → 3. Load Cleaned Dataset → 4. Data Overview → 5. Descriptive Statistics → 6. Group Comparison → 7. Relationship Analysis → 8. Time Series Analysis → 9. Business Insights → 10. Assumptions and Limitations → 11. Conclusion — **complete and in the correct order** |
| Data Cleaning section | **Preserved in full** (Part I, sections 1.1–1.7), no content modifications |
| Charts | **11 PNG images** rendered successfully; checked all 4 edges of each image → 0 clipped pixels (no overlapping labels) |
| Vietnamese font | `DejaVu Sans` — verified **0 missing glyphs** across 28 accented characters; does not depend on system fonts |
| Monthly Orders | Uses `nunique("Order ID")`; total across 48 months = **5,009 orders**, matching the total in the file |
| Average Order Value | = total `Sales` ÷ distinct `Order ID` count; **manually verified** for Technology + 4 regions + 3 segments, with line-item `mean(Sales)` printed alongside to show the discrepancy (Technology: 541.55 vs 452.71) |
| Integrity | `assert` 6 conditions before analysis (9,993 rows, 21 columns, 0 NaN, 5-character postal codes, `Ship Date ≥ Order Date`, anonymized customer names) — **PASS** |
| Figures in the commentary | **No manually entered figures** — every figure is printed by the immediately preceding code cell |

### Main findings

| # | Finding | Figures |
|---|---|---|
| 1 | `Technology` performs best, `Furniture` worst (performance, not scale) | Profit margin 17.40% vs 2.49%; `Furniture` has 33.6% loss-making rows; `Tables` loses USD −17,725 |
| 2 | `Central` is the region requiring review | Lowest profit margin at 7.92%, 31.9% loss-making rows (vs `West` 9.9%) |
| 3 | AOV is nearly equal across groups → differences are in **volume**, not **order value** | Regions: USD 426–484; segments: USD 449–472 (difference ≤ 13.5%) |
| 4 | Growth comes from **more orders with lower values** | Sales +51.5%, profit +88.5%, orders +74.1%, but AOV **fell 13.0%** |
| 5 | Strong seasonal influence | November–December account for 29.5% of sales; maximum/minimum average monthly sales ratio is 5.9 times |
| 6 | Discounts have **no** association with sales | r = −0.028 |
| 7 | Discounts have a **threshold-based, stratified** association with profit | Profit margin +29.51% (0%) → negative from 30%; 6 levels have 100% loss-making rows; r = −0.219 (R² ≈ 4.8%) |
| 8 | Sales at high discount levels **do not disappear**; they become unprofitable sales | Level 0.50: USD 58,918 across 66 rows (average USD 892.71/row > overall average 229.85) |

### Issues identified & resolved in round 2

| # | Issue | Resolution |
|---|---|---|
| E1 | `sns.set_theme(rc={"color": ...})` → `KeyError: 'color' is not a valid value for rcParam` (matplotlib requires the full name `grid.color`) | Changed to `rc={"grid.color": ..., "grid.linewidth": ...}` |
| E2 | An inner docstring inside `code(r'''...''')` closed the outer string prematurely → `SyntaxError` when generating the notebook using `nbformat` | Replaced the inner docstring with a comment |
| E3 | Inconsistent section numbering between Part I (2–8) and Part II (2–11) | Standardized: Part I uses sections `1.x`; Part II retains the assignment's 11 sections |
| E4 | **Incorrect claim**: "from `Discount ≥ 0.32`, 100% of rows make a loss" | Reverified: level 0.40 is only 87.4% → corrected to "6 levels, 0.32/0.45/0.50/0.60/0.70/0.80, have 100%; every level ≥ 0.30 has over 87% loss-making rows". Corrected in the notebook + 2 docs files |
| E5 | Stub `notebook/01_data_preparation_eda.ipynb` duplicated `notebooks/01_data_cleaning_eda.ipynb` and contradicted README | Deleted the stub (contained only `TODO`), retained Hiếu's `notebook/02_linear_regression.ipynb` |

### Issues identified & resolved in round 3 — Final QA (independent audit)

| # | Issue | Resolution |
|---|---|---|
| E6 | **Code error**: cell 94 printed `disc_tbl[[... "corr_disc_profit"]]`, but this column had been removed in cell 83 (correlations within groups with constant `Discount` → `NaN` + RuntimeWarning) → `KeyError` when rerunning from a clean kernel | Removed the column from the print statement; reran `nbconvert --execute --inplace` → **0 errors, 11 rendered images** |
| E7 | **Incorrect claim**: `Furniture` has 33.6% loss-making rows — "nearly twice" the other 2 categories (actually 14.7% → **2.3 times**) | Changed to "more than 2.3 times" (notebook) |
| E8 | **Incorrect claim**: `Consumer` is "nearly twice `Corporate`" (actually **1.6 times**) | Changed to "1.6 times `Corporate`" (notebook) |
| E9 | **Incorrect claim**: `Consumer` has 19.3% loss-making rows — "a lower rate than the other two segments" (actually the **highest** among the 3 segments) | Changed to "the highest rate among the three segments" (notebook) |
| E10 | **Incorrect claim**: "3 negative sub-categories, **all in `Furniture`**" (actually `Supplies` belongs to `Office Supplies`) | Corrected: 2 in `Furniture`, 1 in `Office Supplies` (notebook + `reports/eda_insights.md` + `docs/assumptions_limitations.md` L20) |
| E11 | **Incorrect claim**: `Central` has 31.9% loss-making rows — "nearly twice `West` at 9.9%" (actually **3.2 times**) | Changed to "3.2 times `West`" (notebook + report) |
| E12 | **Ambiguous claim**: "max/min ratio of 5.9 times" did not specify **sales**; "November has 188.25 orders/month, nearly twice the lowest month" (actually **4.65 times**) | Specified "average monthly sales"; corrected the order count ratio to 4.65 times (notebook + report + plan) |
| E13 | **Imprecise claim**: "the rows with the largest losses are concentrated in `Tables` and `Bookcases`" (across all categories, they are actually `Binders` and `Machines`) | Changed to "the rows with the largest losses **within `Furniture`**"; added a note that `Binders`/`Machines` are the 2 sub-categories with the largest losses across all categories (notebook + report) |

---

## 3. Definition of Done (DoD)

### Cleaning (D1–D8) — achieved

- [x] Notebook 01 completes Restart & Run All without errors (102 cells, 0 errors; **Hiếu/Hoàng still need to rerun it on a new computer to satisfy the "another team member's computer" condition**)
- [x] Files in `data_raw/` remain unchanged (SHA-256 matches before/after)
- [x] `data_cleaned/superstore_clean.csv` has the correct path, utf-8-sig encoding, dates in `yyyy-mm-dd` format, and can be read back
- [x] Row count reconciliation printed in the notebook: `9994 − 1 = 9993`
- [x] Every deleted/modified row is accounted for with a count and reason in the cleaning decision table
- [x] 100% of `Postal Code` values have 5 characters; no remaining exceptions
- [x] Data dictionary covers all 21 original columns and states which columns were removed/changed
- [x] `docs/privacy_note.md` records decisions on personal data fields
- [x] `docs/assumptions_limitations.md` records assumptions and limitations, does not interpret correlation as causation, and does not forecast the future

### EDA (D9–D14) — achieved

- [x] Complete descriptive statistics (mean, median, std, min, max, Q1–Q3, IQR, skew, kurtosis) for Sales, Profit, Quantity, Discount
- [x] Explicitly records that the dataset **has no shipping cost column**; uses `Ship Mode` + delivery time as proxy features
- [x] ≥1 group comparison — actually **5** (Category, Sub-Category, Region, Segment, Ship Mode)
- [x] ≥1 relationship analysis — actually **3** pairs (Discount–Sales, Discount–Profit, Sales–Profit) + correlation matrix + heatmap
- [x] 48-month time series analysis + annual comparisons + seasonality + quarterly analysis
- [x] **AOV uses the correct formula** = total Sales ÷ `nunique("Order ID")`, manually verified for 8 groups
- [x] **Order counts use `nunique("Order ID")`** — includes a cell printing the reconciled total of 5,009 orders
- [x] **≥4 charts** — actually **11 charts**, each with a title + axis labels + legend + 1–2 sentences of commentary + explanation of the chart choice
- [x] Every chart uses `plt.tight_layout()` and is checked for overlapping labels (all 4 image edges checked: 0 clipped pixels)
- [x] Each question 1–4 has an answer including: conclusion + figures + chart + business interpretation + limitations
- [x] `docs/assumptions_limitations.md` contains all 7 sections, with no remaining TODO
- [x] Notebook runs from start to finish: **0 errors**, 11 correctly rendered images
