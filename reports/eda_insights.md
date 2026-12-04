# EDA Insights — DHV301 Retail Sales Intelligence

**Owner:** Hưng
**Source:** `data_cleaned/superstore_clean.csv` (9,993 rows × 21 columns) — uses only the cleaned file, without rereading the raw file.
**Notebook:** [`notebooks/01_data_cleaning_eda.ipynb`](../notebooks/01_data_cleaning_eda.ipynb) — sections 5–11.
**Analysis period:** 01/01/2014 – 31/12/2017 (48 complete months, with no missing months).

> **Every figure in this report is printed from the data itself in the notebook.**
> All findings are **observed associations** in historical data — not causal relationships or forecasts of future outcomes.

---

## Quick summary

| Question | One-sentence answer |
|---|---|
| **Q1** Monthly/yearly trends | Sales **+51.5%**, profit **+88.5%**, orders **+74.1%** (2014→2017) — but **AOV fell 13.0%**, meaning growth came from more orders with lower values. Very strong seasonality: November–December account for **29.5%** of sales. |
| **Q2** Product categories | Best: **`Technology`** (profit margin 17.40%). Worst: **`Furniture`** — sales are only 11% lower, but profit is 87% lower, with a profit margin of just **2.49%** and 33.6% loss-making rows. |
| **Q3** Regions & segments | Clear differences in **scale**, almost no differences in **order value** (regional AOV: USD 426–484; segment AOV: USD 449–472). `Central` has the lowest profit margin (**7.92%**); `Home Office` has the highest (**14.05%**). |
| **Q4** Discount level | **No** association with sales (r = **−0.028**). A **threshold-based, stratified** association with profit: profit margin +29.51% at 0% → **negative from 30%**; 6 levels (0.32–0.80) have **100% loss-making rows**. r = −0.219 (R² ≈ 4.8%). |

---

## Q1 — How do sales, profit, and order counts change by month and year?

### Conclusion

All three measures grew strongly during 2014–2017 at different rates and were influenced by year-end seasonality. Most notably, **orders grew faster than sales, leading to lower AOV** — growth in scale came from *more orders with lower values*, rather than larger orders.

### Supporting figures

| Year | Sales | Profit | Orders | AOV | Profit margin | Sales YoY | Profit YoY |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2014 | 483,966 | 49,556 | 969 | 499.45 | 10.24% | — | — |
| 2015 | 470,533 | 61,619 | 1,038 | 453.31 | 13.10% | −2.78% | +24.34% |
| 2016 | 609,206 | 81,795 | 1,315 | 463.27 | 13.43% | +29.47% | +32.74% |
| 2017 | 733,215 | 93,439 | 1,687 | 434.63 | 12.74% | +20.36% | +14.24% |

**Entire period, 2014→2017:** sales **+51.5%**, profit **+88.5%**, orders **+74.1%**, AOV **−13.0%**.

**Monthly peaks / troughs:**

| | Highest | Lowest |
|---|---|---|
| Sales | 11/2017 = USD 118,447.82 | 02/2014 = USD 4,519.89 (a **26-fold** difference) |
| Profit | 12/2016 = USD 17,885.31 | 01/2015 = USD −3,281.01 |
| Orders | 11/2017 = 261 orders | 02/2014 = 28 orders |

**Seasonality:** November–December account for **29.5%** of sales across all 4 years (December alone: 14.2%). By quarter: Q4 accounts for **38.23%**, Q1 just 15.66%. Highest / lowest average monthly sales ratio = **5.9 times** (November: USD 88,115; February: USD 14,938). The seasonal pattern **repeats consistently across all 4 years**.

**Monthly risk:** 2 months have negative profit — 07/2014 (−841.48), 01/2015 (−3,281.01).

### Charts

* **Figure 9** — Monthly trends: sales, profit, orders (`nunique Order ID`)
* **Figure 10** — Annual comparisons + seasonal patterns across 4 years + monthly average line
* **Figure 11** (top-left panel) — Grouped bars by year

**Why these chart types:** the data is a continuous 48-month time series → **lines** show trends and cycles most clearly (bars would obscure continuity). **2 y-axes** place sales and orders alongside each other despite their different scales.

### Business interpretation

The business expanded steadily in sales, profit, and order volume. Profit margin improved from 10.24% to ~13% and then stabilized → growth was **not** driven by riskier selling. 2015 was the only year when sales declined (−2.78%), yet profit still grew +24.34% → a better order mix.

### Limitations of the claim

* Only 4 years of data → **insufficient** to identify long-term cycles or test statistical trends with confidence.
* Strong seasonality (max/min average monthly sales = 5.9 times) → **avoid directly comparing different months**; compare the same month across years.
* The 2 months with negative profit show substantial monthly volatility → use caution when making monthly decisions.
* No cost, promotion, or investment data → **the causes of growth cannot be determined**.
* "AOV fell" is an **observed pattern**, not a conclusion about its mechanism. It could reflect shifts in the product category mix or a one-off factor.

---

## Q2 — Which product categories perform best and worst in terms of sales and profit?

### Conclusion

`Technology` performs best in **both** sales and profit. The **worst performer is `Furniture`** — not because it has the lowest sales, but because its **profit margin is only 2.49%**, around 7 times lower than the other two categories, despite sales being only 11% lower.

### Supporting figures

| Category | Sales | Profit | Quantity | Orders | AOV | Profit margin | % loss-making rows |
|---|---:|---:|---:|---:|---:|---:|---:|
| **Technology** | **836,154** | **145,455** | 6,939 | 1,544 | **541.55** | **17.40%** | 14.7% |
| Furniture | 741,718 | 18,463 | 8,026 | 1,764 | 420.48 | **2.49%** | **33.6%** |
| Office Supplies | 719,047 | 122,491 | **22,906** | 3,742 | 192.16 | 17.04% | 14.7% |

* `Technology` accounts for **36.4%** of sales but **50.8%** of profit.
* `Furniture`: sales are **11.3%** below `Technology`, but profit is **87.3%** lower.
* `Furniture` has the highest percentage of loss-making rows: **33.6%** (713/2,120 rows).

**Three different business models:** `Technology` = high order value, low volume · `Office Supplies` = high volume, low AOV but still good profit through volume · `Furniture` = high sales but losses on deeply discounted line items.

**Sub-category level (a closer look):**

| Worst | | Best | |
|---|---:|---|---:|
| `Tables` | **−17,725.48** (margin −8.56%) | `Copiers` | **55,617.82** |
| `Bookcases` | −3,472.56 (margin −3.02%) | `Phones` | 44,515.73 |
| `Supplies` | −1,189.10 (margin −2.55%) | `Accessories` | 41,936.64 |

2 of the 3 negative-profit sub-categories belong to `Furniture` (`Tables`, `Bookcases`); `Supplies` belongs to `Office Supplies`. Notably, `Copiers` has only **68 orders** but generates USD 55,618 in profit — AOV **USD 2,198.94/order**, the highest across all product groups.

### Charts

* **Figure 3** — Grouped bars for sales & profit by Category + profit margin by Category
* **Figure 11** (top-right panel) — Profit margin by product category

**Why these chart types:** **grouped bars** compare two measures (sales, profit) on the same monetary axis across three discrete categories — bar lengths allow direct comparisons and are easier to read than lines. The second panel separates **profit margin (%)**, because sharing an axis with sales would obscure the most important finding.

### Business interpretation

`Furniture`'s issues are concentrated in `Tables` and `Bookcases` — product groups with high order values but frequent deep discounts (details in Q4). (Across all categories, `Binders` — `Office Supplies` — and `Machines` — `Technology` — are the two sub-categories with the largest losses.) These are the clearest candidates for reviewing discount policy.

### Limitations of the claim

* `Furniture` has 33.6% loss-making rows but still has positive category-level profit → **do not say "Furniture makes a loss"**. It is a *low-performing* category, not a loss-making category.
* No shipping cost or selling expense columns → **the root causes cannot be determined**. "Shipping costs for heavy items" is a plausible hypothesis for `Tables`/`Bookcases`, but **cannot be verified** using this data.
* Category-level analysis is subject to Simpson's effect → examine sub-categories before drawing conclusions, and conclusions at that level remain descriptive.

---

## Q3 — How do regions and customer segments differ?

### Conclusion

Regions and segments **differ clearly in scale** (sales, orders) **but have almost no difference in average order value**. The most notable cases are `Central` (lowest profit margin) and `Consumer` (lowest profit margin despite the highest sales).

### Supporting figures — by region

| Region | Sales | Profit | Orders | **AOV** | Profit margin | % loss-making rows |
|---|---:|---:|---:|---:|---:|---:|
| West | **725,458** | **108,418** | 1,611 | 450.32 | 14.94% | 9.9% |
| East | 678,500 | 91,535 | 1,401 | **484.30** | 13.49% | 19.4% |
| Central | 501,240 | 39,706 | 1,175 | 426.59 | **7.92%** | **31.9%** |
| South | **391,722** | 46,749 | 822 | 476.55 | 11.93% | 16.0% |

### Supporting figures — by segment

| Segment | Sales | Profit | Orders | **AOV** | Profit margin | % loss-making rows |
|---|---:|---:|---:|---:|---:|---:|
| Consumer | **1,161,401** | **134,119** | 2,586 | 449.11 | 11.55% | 19.3% |
| Corporate | 706,146 | 91,979 | 1,514 | 466.41 | 13.03% | 18.4% |
| Home Office | 429,372 | 60,311 | 909 | **472.36** | **14.05%** | 17.5% |

### Three notable comparisons

1. **AOV is nearly equal across segments:** USD 449.11 / 466.41 / 472.36 — a maximum difference of **5.2%** — while sales differ by up to **2.7 times** and orders by **2.8 times**. → Segments differ in *customer counts and purchase frequency*, with almost no difference in *value per purchase*.
2. **Small AOV differences across regions:** USD 426.59 – 484.30 (a 13.5% difference), compared with a 1.85-fold difference in sales. → Regional scale depends more on *customer counts* and less on *order value*.
3. **`Central` warrants attention:** third-highest sales but the lowest profit (39,706) and profit margin (**7.92%**), with **31.9% loss-making rows** — **3.2 times** `West` (9.9%). Conversely, `South` has the lowest sales but a profit margin of 11.93%, **higher than `Central`**.

### Charts

* **Figure 4** — Horizontal bars for profit by region and segment
* **Figure 5** — AOV bars by region and segment
* **Figure 11** (bottom-left panel) — Side-by-side AOV comparison

**Why these chart types:** **horizontal bars** accommodate long group names ("Office Supplies", "Home Office") — horizontal labels are easier to read, and ascending order enables quick comparison. AOV is a **single measure** compared across a few discrete groups → bar length is the clearest representation; placing groups side by side immediately reveals that AOV is nearly equal, despite large differences in sales.

### Business interpretation

Sales are concentrated in `West`/`East` and the `Consumer` segment, but **profitability is strongest elsewhere**: `Home Office` has the highest profit margin (14.05%) and AOV. `Central` has both low sales and a low profit margin → a candidate for reviewing discount policy and shipping costs.

### Limitations of the claim

* Only **4 regions** → very low statistical power; **statistical significance cannot be tested** or regional trends inferred from n = 4.
* There are 531 cities / 49 states but **no geographic cost data** → the reasons for `Central`'s poor performance cannot be decomposed.
* `Consumer` is the largest segment (50.6% of sales) → conclusions are affected by sample weighting.
* No new/returning customer data → **cannot** conclude which segment has better "retention".
* AOV here is order value **observed during 2014–2017**, not customer lifetime value (CLV).

---

## Q4 — How is the discount level related to sales and profit?

### Conclusion

Discounts have **no meaningful association with sales** at the line-item level (r = −0.028), but have a **threshold-based, stratified association with profit**: below 30%, transactions remain profitable; **at 30% and above, more than 87% of rows make a loss** (and 100% at the 6 levels 0.32/0.45/0.50/0.60/0.70/0.80). Sales at high discount levels **do not disappear** — they **become unprofitable sales**.

### Supporting figures

| Discount | Rows | Sales | Profit | **Profit margin** | % loss-making rows |
|---|---:|---:|---:|---:|---:|
| 0.00 | 4,798 | 1,087,908 | 320,988 | **+29.51%** | 0.0% |
| 0.10 | 94 | 54,369 | 9,029 | +16.61% | 4.3% |
| 0.15 | 52 | 27,559 | 1,419 | +5.15% | 32.7% |
| 0.20 | 3,657 | 764,594 | 90,337 | +11.82% | 13.7% |
| 0.30 | 226 | 102,945 | −10,357 | **−10.06%** | 91.6% |
| 0.32 | 27 | 14,493 | −2,391 | −16.50% | **100.0%** |
| 0.40 | 206 | 116,418 | −23,057 | −19.81% | 87.4% |
| 0.45 | 11 | 5,485 | −2,493 | −45.45% | **100.0%** |
| 0.50 | 66 | 58,919 | −20,506 | −34.80% | **100.0%** |
| 0.60 | 138 | 6,645 | −5,945 | −89.46% | **100.0%** |
| 0.70 | 418 | 40,620 | −40,075 | −98.66% | **100.0%** |
| 0.80 | 300 | 16,964 | −30,539 | **−180.03%** | **100.0%** |

**Correlation coefficients:**

| Pair | r | R² | Strength |
|---|---:|---:|---|
| `Discount` ↔ `Sales` | **−0.028** | 0.08% | Very weak — almost no linear association |
| `Discount` ↔ `Profit` | **−0.219** | 4.8% | Weak, negative |
| `Sales` ↔ `Profit` | **+0.479** | 23.0% | Moderate, positive |
| `Quantity` ↔ `Profit` | +0.066 | 0.4% | Very weak |

**Outlier impact checks:**

* `Sales` ↔ `Profit`: r = 0.479 overall → **0.313** when restricted to `Sales ≤ 5,000` → **0.204** with `log1p(Sales)`.
* `Discount` ↔ `Profit`: r = −0.219 overall → **−0.071** when considering only non-loss-making rows.

→ Much of the signal comes from the loss-making rows themselves and a few very high-value rows. **Both approaches must be reported.**

**Key point:** sales at a discount level of 0.50 are still **USD 58,918.54 across 66 rows** (average USD 892.71/row, higher than the overall average of USD 229.85) → loss-making line items can still have high sales. **There is no evidence that discounts cause lost sales.**

### Notable outliers

| Row | Category / Sub-Category | Sales | Discount | Profit |
|---|---|---:|---:|---:|
| Row ID 7773 | Technology / Machines | 4,499.99 | 0.70 | **−6,599.98** |
| Row ID 684 | Technology / Machines | 7,999.98 | 0.50 | −3,839.99 |
| Row ID 9775 | Office Supplies / Binders | 2,177.58 | 0.80 | −3,701.89 |
| Row ID 6827 | Technology / Copiers | 17,499.95 | **0.00** | **+8,399.98** |
| Row ID 2698 | Technology / Machines | **22,638.48** | 0.50 | −1,811.08 |

* The worst loss-making row (−6,599.98) is **761 times** the median line-item profit (USD 8.67).
* Paradox: `Copiers` sold **without a discount** for USD 17,499.95 → profit 8,399.98 (the highest profit). This shows that discounts are not the only route to high sales.

### Charts

* **Figure 7** — Discount vs Profit scatter plot, colored by Category (with a zoomed loss-region panel)
* **Figure 8** — Sales vs Profit scatter plot + group regression lines + Profit boxplot by Discount
* **Figure 11** (bottom-right panel) — Profit margin by discount level
* **Figure 6** — Correlation matrix heatmap

**Why these chart types:** a **scatter plot** shows each pair of observations, revealing both the overall trend *and* prominent outliers — information that a single correlation coefficient cannot provide. Coloring by Category checks whether relationships differ across product groups. A zoomed loss-region panel is necessary because most data clusters near the origin, obscuring the −3,000…500 range. A **heatmap** provides an overview of variable pairs in a color grid, using `center=0` to put zero at the midpoint and make positive/negative colors symmetric, avoiding misleading color scales.

### Business interpretation

There appears to be a clear **business risk threshold** around 30%: below it, discounted transactions still produce positive profit; at and above it, the discount exceeds the product's original profit margin and transactions almost always make a loss. The issue is **performance**, not **scale**.

### Limitations of the claim — points to emphasize

> **Do not conclude that "discounts cause losses".** The data only supports saying **there is an association**. Three specific reasons:
>
> 1. **Reverse correlation is quite possible.** Deeply discounted products are often **nearly out of stock** or **deliberately being cleared from inventory**. In that case, "high discounts" and "low profit" are **two outcomes of the same cause** (the inventory situation), rather than discounts causing losses.
> 2. **Missing control variables.** There are no columns for cost of goods, shipping costs, inventory, or liquidation costs → "sales decline because of discounts" cannot be separated from "costs increase". Deep discounts often coincide with **lower cost of goods** for inventory items.
> 3. **No experiment, no control group, no random assignment** → no causal explanation can be verified.

* r = −0.219 is a **weak** association; R² ≈ 4.8% → discount level **explains only ~5% of the variation** in line-item profit. Discount levels cannot be used to predict profit.
* Discounts are **not random**: 48.01% of rows have no discount, and discounts are concentrated in certain product groups → comparisons across discount levels are **unbalanced in product characteristics**.
* Levels 0.32 / 0.45 / 0.60 have only 11–138 rows → small samples, with low confidence in conclusions for individual levels. The more reliable conclusion is the **threshold pattern around 30%**.
* This is a **historical** analysis, not a basis for claiming the ability to forecast future profit.

---

## Summary of key figures

| Metric | Value |
|---|---|
| Rows / orders / customers | 9,993 / 5,009 / 793 |
| Date range | 03/01/2014 – 30/12/2017 (48/48 months) |
| Total sales / profit | USD 2,296,919.49 / 286,409.08 |
| Overall profit margin | 12.47% |
| Loss-making rows (`Profit` < 0) | 1,870 (18.71%) across 1,318 orders |
| `Sales`: mean / median / max | 229.85 / 54.48 / 22,638.48 (skew 12.97) |
| `Profit`: mean / median / min–max | 28.66 / 8.67 / −6,599.98 … 8,399.98 (skew 7.56) |
| `Discount`: mean / median / % = 0 | 0.1562 / 0.20 / 48.01% |
| Overall AOV | USD 458.56 |
| Charts in the notebook | 11 |

---

## Handover to linear regression (Hiếu)

Suggested variables, **not** model results (Linear Regression is outside this scope):

1. **Variables to consider for the model:** `Category`, `Sub-Category`, `Region`, `Segment`, `Ship Mode`, `Discount`, `Quantity`, and time variables extracted from `Order Date` (`Year`, `Month`, `Quarter`).
2. **Do not** include in `X`: `Row ID`, `Order ID`, `Customer ID`, `Customer Name` (identifiers), `Profit` (calculated from `Sales` itself), raw `Order Date`/`Ship Date`.
3. Consider `log1p` for `Sales` because of its highly skewed distribution (skew 12.97).
4. Keep rows with the same `Order ID` in the same set when splitting train/test (2,471/5,009 orders have ≥2 rows → information leakage if split randomly by row).
5. Include a `DummyRegressor` baseline and report MAE/RMSE alongside R².
6. EDA context for interpretation: `Discount` is not independent of `Category` (M5 in `assumptions_limitations.md`).

---

## Related documentation

* [`docs/assumptions_limitations.md`](../docs/assumptions_limitations.md) — assumptions G1–G12, Order Value limitations OV1–OV7, dataset limitations L1–L21
* [`docs/data_dictionary.md`](../docs/data_dictionary.md) — data dictionary + Cleaning Decision Log
* [`docs/privacy_note.md`](../docs/privacy_note.md) — PII risk assessment and anonymization decisions
* [`DEVELOPMENT_PLAN.md`](../DEVELOPMENT_PLAN.md) — implementation plan and status of each task
