# Assumptions and limitations

**Owner:** Hưng\
**Scope:** all Data Cleaning (D1–D8) + EDA (D9–D14), and the team's linear regression analysis\
**Data:** `data_cleaned/superstore_clean.csv` (9,993 rows × 21 columns, exported from `data_raw/Sample - Superstore.csv`)\
**Updated:** after completing EDA — added assumptions, limitations and quantitative checks for D9–D14\
**Reference notebook:** `notebooks/01_data_cleaning_eda.ipynb` (section 10 — Assumptions and Limitations)

---

## 1. Data processing assumptions

Each assumption below is a **decision that affects the analysis results**. They are documented so readers can see which premises support each conclusion.

### G1. One row is one line item in an order

Each row is **one line item**, rather than one order. Therefore:

- Count orders using `nunique("Order ID")` → **5,009 orders**, rather than 9,993 rows.
- Calculate average order value by grouping by `Order ID` before taking the average. A row-level average gives a different result and is semantically incorrect.
- Row-level sales, profit, quantity and discounts remain **additive** because they are additive measures.
- **Average Order Value (AOV) = the group's total `Sales` ÷ the number of distinct `Order ID` values in the group.** Do not use row-level `mean(Sales)`. Specific check for `Technology`: 836,154.03 / 1,544 orders = **USD 541.55/order**, whereas row-level `mean(Sales)` is only USD 452.71 — a 19.6% difference.

### G2. `Postal Code` lost leading zeros, and restoring them is justified

438 rows have 4-digit postal codes. The team assumes a leading `0` was lost during export and **restores it using `zfill(5)`**.

Rationale: (1) exactly 438 rows, as stated in the assignment; (2) these rows belong to 6 states with codes beginning with `0` (MA, NJ, CT, RI, NH, ME); (3) each `(City, State)` has exactly one 4-digit code → no evidence of conflicting codes; (4) restored codes do not match any existing 5-digit codes; (5) the original file **retained** the leading zero in `05408` (Burlington, Vermont) → leading-zero loss is inconsistent within the source itself.

**This is an inference, not data recovered from an external source.** The team has no official postal-code lookup table for independent verification. If any of these 438 codes were actually valid 4-digit codes (rather than codes missing a leading zero), the restored value would be wrong. However, `Postal Code` **is not used** in any business calculation in the analysis — it only describes geography — so this risk does not affect any conclusion.

### G3. Negative `Profit` represents genuine transactions rather than noise

1,871 rows (18.72%) have negative `Profit`, totaling −156,119.23 across 1,318 orders. The team **retains all of them** and interprets them as the result of deep discounts, clearance or damaged goods.

Rationale: losses show a consistent pattern by discount level — at **6 levels**, `Discount` = 0.32 / 0.45 / 0.50 / 0.60 / 0.70 / 0.80, **100% of rows are loss-making** (compared with 91.6% at 0.30 and 87.4% at 0.40); no rows with `Discount = 0` are loss-making. This is structured business behavior rather than random noise.

**Had the team removed these rows**, the Question 4 analysis would lose all its evidence and the conclusion "deep discounts are unrelated to profit" would be entirely wrong. Retaining them is therefore mandatory rather than optional.

### G4. A genuine duplicate matches on **all** 20 remaining columns

The team removes only **exact** duplicates (excluding `Row ID`), rather than rows matching only on `(Order ID, Product ID)`.

Rationale: 8 groups share `(Order ID, Product ID)`, but 7 differ in `Quantity`/`Sales`/`Profit` → these are valid separate lines within the same order (repeat purchases or lines split by price). Only 1 group matches exactly.

### G5. The data is historical rather than forecast data

The entire analysis describes **what happened** in 2014–2017. No model is used to forecast sales, profit or order counts for subsequent periods.

### G6. `Order ID` is an order identifier rather than a geographic code

The `CA-` and `US-` prefixes in `Order ID` **are not** state codes. Their distribution across states is very uneven (`CA-` appears in all 4 regions), so inferring location from `Order ID` is incorrect. Postal codes and the `State` column are the appropriate geographic sources.

### G7. The year in `Order ID` is the system's ID-assignment year rather than the order year

7 rows have `Order Date` 2016-12-31 but 2017 in `Order ID`. The team interprets this as an ID-assignment convention (year-end orders carry the delivery-year code) and **retains them unchanged**. Use `Order Date` for time analysis rather than the year in `Order ID`.

### G8. Group profit margin = total `Profit` ÷ total `Sales`

**Aggregate first, then divide**, rather than averaging individual row ratios. The two approaches differ substantially with strongly skewed distributions — and `Profit` is strongly skewed (skewness 7.56). For `Technology`, the approach used in EDA gives 17.40%.

### G9. `Order Date` is the primary business date

All trend, seasonality and year comparisons use `Order Date`, **rather than** the year in `Order ID` (see G7). `Ship Date` is used only for delivery time; `Ship Date` extends to 5 January 2018 because of orders placed in late 2017.

### G10. Outliers in `Sales`/`Profit` are genuine transactions

Retain all 1,870 loss-making rows after deduplication. Consequently, group comparisons must **also** report medians or ratios, rather than only totals and means — see L13.

### G11. `Ship Date` reflects the actual delivery date

Used to calculate delivery time (`Ship Date` − `Order Date`): median 4 days, maximum 7 days, no negative values.

### G12. Do not infer causation from correlation

Every EDA finding is an **observed association**. Required wording: "is associated with", "accompanies", "occurs alongside". Prohibited: "causes", "produces", "leads to" — see section 4.

---

## 1b. Specific limitations when calculating **Order Value** (read carefully)

These are the most important EDA limitations because AOV is used to compare regions and segments.

| # | Limitation | Implication |
|---|---|---|
| OV1 | **AOV is not customer lifetime value (CLV).** It covers only orders **observed from January 2014 to December 2017**. | The business does not know how often a customer will return. Do not write "`Home Office` customers are worth USD 472/order" as a lasting attribute of the segment. |
| OV2 | **AOV is affected by the product-category mix.** A region may have low AOV simply because it sells more low-value products, rather than because its customers are less valuable. | For example, `Office Supplies` has the lowest AOV (USD 192.16) but a high profit margin (17.04%). **Do not use AOV alone to judge "customer quality".** |
| OV3 | **A group's order count counts orders *containing* that group**, rather than orders *containing only* that group. A mixed order can appear in all 3 Categories. | Summing order counts for the 3 Categories (1,544 + 1,764 + 3,742 = **7,050**) **exceeds** the actual total (5,009). Therefore, calculate AOV **on each group's own set of orders**; never add or average these values across groups. |
| OV4 | **AOV does not weight orders.** A USD 5,000 order and a USD 20 order each count as 1 order. | AOV depends heavily on a few large orders. For `Technology`, AOV is USD 541.55 while median order value is much lower — report the median alongside it. |
| OV5 | **There are no shipping-cost or cost-of-goods columns** → the underlying profit margin cannot be calculated. | The effects of costs and discounts cannot be separated in negative `Profit`. |
| OV6 | **Group-level average order values differ very little** (regions USD 426–484; segments USD 449–472). | Differences are small, while statistical uncertainty could exceed them. EDA therefore **does not** assert that "this region has higher-value orders" — it only describes the difference. |
| OV7 | **There is no new/returning customer information.** | Customer acquisition and retention cannot be analyzed. |

---

## 2. Dataset limitations

| # | Limitation | Implication for the analysis |
|---|---|---|
| L1 | **Sample data attributed to Tableau by its Kaggle uploader**, for educational purposes only; not verified data from a real retail business | Results cannot be used for real-world business decisions. All conclusions apply only within this assignment. |
| L2 | **Only one country** (`United States`), 49 states, 531 cities | No basis for comparison with international markets or conclusions about global trends. |
| L3 | **Only 4 regions** (`Central`, `East`, `South`, `West`) — Tableau's internal grouping | Regional analysis has only 4 levels and low statistical power; regional trends cannot be inferred from n = 4. |
| L4 | **Uneven distribution over time**: sales rise from 483,966 (2014) to 733,215 (2017); November–December accounts for **29.5%** of sales across all 4 years (December alone: 14.2%) | Conclusions about "growth" must acknowledge strong seasonality. January–February is usually the lowest period. |
| L5 | **No columns for costs, new/returning customers, promotion codes or inventory history** | Marginal profit on sales cannot be calculated (only product `Profit` is available); customer acquisition and promotional effectiveness cannot be analyzed. |
| L6 | **No list-price / cost-of-goods columns** | `Profit` is supplied and cannot be independently verified. "Discounting" and "increased costs" cannot be separated in negative `Profit`. |
| L7 | **One row = one line item, but there is no separate order-header table** | 2,471 of 5,009 orders have at least 2 rows (maximum 14 rows/order). There are no direct fields for "number of distinct products in an order" or "number of product categories in an order" — these must be derived using groupby. |
| L8 | **Data ends on 31 December 2017** (`Ship Date` extends to 5 January 2018) | Seasonal effects in 2018 cannot be checked; there is no COVID-period data for comparison. |
| L9 | **Only 4 years of data (48 months, all months present)** | Sufficient to describe trends and seasonality; **insufficient** to establish long-term cycles or robust statistical trend tests. |
| L10 | **16 product names share multiple `Product ID` values** (up to 10 IDs per name) | Grouping by `Product Name` may incorrectly merge different products. Product analysis should use `Product ID` or `Sub-Category`. |
| L11 | **`Row ID` is a row sequence number with no business meaning** | Using `Row ID` as a model input is incorrect — it is only an identifier and is negatively correlated with chronological order. |
| L12 | **`Sales` is strongly right-skewed** (median 54.48, max 22,638.48; 1,167 rows outside 1.5× IQR) | Linear regression on untransformed `Sales` will not yield stable residuals; consider a log transformation or another model — see model limitations below. |
| L13 | **Outliers strongly influence correlation coefficients** — quantitatively checked in EDA | r(`Sales`,`Profit`) = 0.479 across all data, but only **0.313** when restricting `Sales ≤ 5,000`, and **0.204** with `log1p(Sales)`. Similarly, r(`Discount`,`Profit`) = −0.219 falls to **−0.071** after excluding loss-making rows. → **Both approaches must be reported**, rather than a single number. |
| L14 | **Negative `Profit` dominates mean statistics for loss-making groups.** The worst loss-making row, −USD 6,599.98, is **761 times** median row profit (USD 8.67) | Groups with high loss-line rates (`Furniture` 33.6%, `Central` 31.9%) must be evaluated using **profit margin** and **median profit**, rather than total profit alone. |
| L15 | **`Discount` is an ordered discrete variable (12 levels) with a skewed distribution** (48.01% are 0; skewness 1.68) | It is not a purely continuous variable. Comparisons across discount levels **are not balanced for product characteristics** (discounts occur only in certain groups) → discount level cannot be interpreted separately from product category. |
| L16 | **Discount levels 0.32 / 0.45 / 0.60 have only 11–138 rows** | Conclusions for individual levels have low reliability. The **trend around a ~30% threshold** is more reliable. |
| L17 | **`Quantity` has little variation** (only 1–14, concentrated around 2–5; 14 unique values) | r(`Quantity`,`Profit`) = 0.066 → almost no information for row-level analysis. |
| L18 | **`Customer ID` / `Customer Name` are anonymized** as `CUST-nnn` | Useful for grouping and counting customers (793 customers), but **not** as predictors; customer-level deduplication cannot be independently verified. |
| L19 | **`Order ID` has inconsistent `CA-`/`US-` prefixes** | Do not use it to infer state or year (see G6, G7). |
| L20 | **`Sub-Category` has 17 groups, including 3 with negative profit** (`Tables` −17,725.48; `Bookcases` −3,472.56; `Supplies` −1,189.10) — the first two belong to `Furniture`, while `Supplies` belongs to `Office Supplies` | Category-level conclusions (`Furniture` profit margin 2.49%) average very different components → investigate sub-categories before making decisions. |
| L21 | **No satisfaction ratings, return rates or promotion codes** | The effects of delivery speed (`Ship Mode`) and the effectiveness of individual promotional campaigns cannot be evaluated. |

---

## 3. Questions with **insufficient data for a conclusion**

| Question | Status | Reason |
|---|---|---|
| "What **discount rate** still allows positive profit?" | **Cannot conclude** | No list-price or cost-of-goods columns → cannot separate "sales reduced by discounts" from "increased costs". Only the **observed correlation** between discount level and profit can be described. |
| "Do orders with more distinct products have better profit?" | **Cannot conclude** | There is no order-header table; the number of product groups per order must be derived. It can be reported as a descriptive finding, without claiming causality. |
| "Do `Home Office` customers have higher order values because they buy less often?" | **Cannot conclude** | There is no purchase-history data over time for each customer (many customers have only 1 recorded purchase in this period). |
| "What caused sales growth from 2014 to 2017?" | **Cannot conclude** | No cost, investment, store-expansion or price-change data → growth drivers cannot be decomposed. |
| "Which discount strategy is optimal?" | **Cannot conclude** | Relationships between discounts and sales volume, costs and repeat revenue are missing. The dataset is insufficient for optimization. |
| "What is the relationship between delivery speed and customer satisfaction?" | **Insufficient data** | No satisfaction-rating or return-rate columns. |

---

## 4. Interpretation limits: correlation **IS NOT** causation

This is the most important point when reading the team's results.

- Every finding in this project is an **observed association** in historical data, described with "is associated with", "accompanies" or "occurs alongside".
- **Do not** use statements such as "discounting **causes** losses", "the region **produces** high sales" or "the discount policy **led to**…" — these interpretations go beyond what the data can establish.
- Specific reasons:
  1. **No experiment.** There is no control group or random assignment.
  2. **Unobserved confounders may exist**: shipping costs, cost of goods, seasonal promotions or differences between stores.
  3. **Reverse causality is possible.** For example, heavily discounted products may be **nearly out of stock** or **deliberately marked down to clear inventory** → "higher discounts accompany lower profit" may reflect inventory conditions rather than the discount level itself.
  4. **Linear regression does not establish causation.** Model coefficients describe only the linear fit within observed data. Even good test-set predictions do not establish the effect of an intervention.
- Implication for the team's regression analysis: write *"variable X is associated with sales, with an estimated coefficient of …"*, **rather than** *"increasing X increases sales by …"*.

### 4.1 Application to the main EDA finding

**Finding:** at discount levels of 0.32 and above, **100% of rows are loss-making**; profit margin changes from +29.51% (level 0) to negative from level 0.30.

| **INCORRECT** wording (do not use) | **CORRECT** wording |
|---|---|
| "Deep discounts **cause** losses on 100% of rows at levels of 32% and above." | "At discount levels of 32% and above, **100% of observed rows are loss-making**; group profit margins **are associated with** high discounts and become negative from the 30% level." |
| "The 40% discount policy **produced** USD 16,187.40 in losses in `Furniture`." | "Rows with 40% discounts **recorded** total losses of USD 23,057.05; the **observed correlation** between discounts and profit is weak (r = −0.219)." |
| "The `Central` region **produces** a low profit margin of 7.92%." | "`Central` **has** the lowest observed profit margin (7.92%) alongside the highest loss-line rate (31.9%); the cause **cannot be established** from this data." |

**Three specific reasons why causality cannot be established for Discount–Profit** (most detail in Question 4, section 9 of the notebook):

1. **Reverse causality is highly plausible.** Heavily discounted products may be **nearly out of stock** or **deliberately cleared from inventory**. "Higher discounts" and "lower profit" can then be **two consequences of the same cause** (inventory conditions), rather than discounts generating losses.
2. **Missing control variables.** No cost-of-goods, shipping-cost, inventory or clearance-cost columns → cannot separate "sales reduced by discounts" from "increased costs".
3. **No experiment, control group or random assignment.** All causal explanations remain unverified.

**Quantitative constraint:** r(`Discount`,`Profit`) = −0.219 corresponds to **R² ≈ 4.8%** → discount level explains very little variation in row-level profit. Discount level cannot be used to predict an individual row's profit.

**Important note:** the data **does not** show that discounts reduce sales — r(`Discount`,`Sales`) = −0.028 (almost no linear association), and total sales at the 0.50 discount level are still USD 58,918.54 across 66 rows (mean USD 892.71/row, above the overall mean of USD 229.85). The issue is **efficiency**, rather than **scale**.

---

## 5. Specific limitations of linear regression (owned by Hiếu)

Based on empirical checks in `notebooks/02_linear_regression.ipynb`:

| # | Verified limitation | Response & actual result |
|---|---|---|
| M1 | **One order has multiple rows** → rows within an order are not independent. Random row-level splitting leaks data. | Applied `GroupShuffleSplit` by `Order ID` (80% train – 20% test, `random_state=42`). The 1,002 Test orders have no overlap with Train (0% data leakage). |
| M2 | **`Sales` is strongly right-skewed** (L12) with large outliers. | Compared original OLS ($R^2 = 0.3131$, $MAE = 216.54$ USD, $RMSE = 502.05$ USD) with the $\ln(1+Sales)$ model ($R^2_{\log} = 0.5701$, $MAE = 165.31$ USD, $RMSE = 520.44$ USD). Log reduces MAE but increases RMSE; R² values in different spaces are not directly comparable. |
| M3 | **Exclude leakage variables and identifiers**: `Row ID`, `Order ID`, `Customer ID`, `Customer Name`, `Product ID`, `Product Name`, `Profit`. | All identifiers and outcome variables are excluded from $X$. Time is decomposed into `Order_Year` and `Order_Month`. |
| M4 | **A DummyRegressor baseline** is required for comparison. | The baseline predicts the train mean ($227.67$ USD), giving $R^2 = -0.0003$, $MAE = 273.26$ USD. Multiple regression performs clearly better (MAE reduced by USD 56.72, approximately ~20.8% less error). |
| M5 | **Homoscedasticity is violated (heteroscedasticity)**. | The residual plot shows an expanding fan shape for large orders. Estimation error increases as actual sales increase. |
| M6 | **$R^2 = 31.31\%$ indicates a moderate fit**. | About 68.7% of test-set variance remains unexplained. Missing unit list prices (`Unit Price`), nonlinear relationships and unobserved variables are possible explanations; their individual contributions have not been quantified. The team reports the figures honestly without cherry-picking the seed. |
| M7 | **Do not infer causation from regression coefficients**. | Coefficients such as `Sub-Category_Copiers` ($\approx +2,035.40$ USD), `Discount` ($\approx -303.48$ USD), `Quantity` ($\approx +57.47$ USD) reflect only **observed associations** in historical 2014–2017 data. |

---

## 6. Nature of the analysis

> **This is historical data analysis, NOT a forecast of the future.**

- Every chart and figure describes **what happened** from January 2014 to December 2017.
- No conclusions are made about sales, profit or order counts after 2017.
- If the presentation needs a statement about the future, explicitly label it a **qualitative assessment based on observed trends**, rather than a validated forecast.
- The team's regression model **measures the fit of a linear model on historical data**, rather than forecasting.

### 6.1 Application to EDA conclusions (D9–D14)

| EDA conclusion | Why it **is not** a forecast |
|---|---|
| "Sales increased 51.5% from 2014 to 2017" | Describes **the past**. It does not imply a further 51.5% increase in 2018 — seasonality, supply and demand, and market behavior all change. |
| "AOV decreased 13.0% from 2014 to 2017" | No basis for saying AOV will keep decreasing. This could reflect a shift in product-category mix or a one-off factor. |
| "Seasonality: November–December accounts for 29.5% of sales" | A characteristic of the **observed 2014–2017 period**. Promotional schedules, holidays and purchasing behavior may change. |
| "Profit margin is negative at discount levels of 30% and above" | An **observation in historical data**. It is not an optimal threshold for the future, as cost structures and costs of goods may change. |
| "Growth comes from more orders with smaller values" | An **interpretation of a descriptive observation**, rather than a conclusion about the mechanism. The actual cause cannot be established (see L5, L6). |

**Presentation rule:** any wording about the future must explicitly state that it is a **qualitative assessment based on observed trends**, conditional on "trends and the business mix remaining substantially unchanged".

---

## 7. Traceability matrix: EDA conclusions ↔ applicable limitations

| EDA conclusion | Figures | Limitations to read alongside |
|---|---|---|
| `Technology` performs best, `Furniture` worst | Profit margin 17.40% vs 2.49%; 33.6% loss-making rows | L14, L20, OV2 |
| `Central` has the lowest profit margin | 7.92%, 31.9% loss-making rows | L3 (n = 4 regions), L5 |
| AOV is nearly equal across groups | USD 426–484 (regions), USD 449–472 (segments) | OV1–OV4, OV6 |
| Discounts have a weak association with profit | r = −0.219, R² ≈ 4.8% | L13, L15, L16, section 4.1 |
| Growth from 2014 to 2017 | Sales +51.5%, profit +88.5%, orders +74.1% | L4, L9, section 6.1 |
| AOV fell 13.0% | USD 499.45 → 434.63 | OV4, section 6.1 |
| November–December accounts for 29.5% of sales | USD 352,461 + 325,293 | L4, L9 |
