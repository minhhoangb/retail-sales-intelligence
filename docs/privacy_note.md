# Privacy and responsible data sharing

**Owner:** Hưng\
**Related:** section 5.4 (D6) of [`notebooks/01_data_cleaning_eda.ipynb`](../notebooks/01_data_cleaning_eda.ipynb)\
**Applies to:** `data_cleaned/superstore_clean.csv`

---

## 1. Source and permitted use

- Source: [Superstore Dataset – Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final), uploaded by `vivek468`.
- The Kaggle description states that the data is **for educational purposes only**. The team cites this source wherever the dataset is used.
- According to the uploader, the data originated from Tableau; **it has not been verified as data from an actual retail business**.
- The team uses the dataset for the DHV301 coursework, with no commercial use.

---

## 2. Risk assessment by field

This assessment considers the **actual characteristics** of the dataset, rather than column names alone.

| Field | Characteristics in the dataset | Information type | Risk | Treatment in cleaned data |
|---|---|---|---|---|
| `Customer Name` | 793 personal names; a one-to-one relationship with `Customer ID`; 30 names do not follow Title Case, mainly surnames with `Mc`/`Mac`/`De`/`La` prefixes; only two actual capitalization errors (`Dean percer`, `Dorris liebe`); names may be shared by different people | **Direct personal identifier** | **High** | **Replace all values with pseudonyms `CUST-001`…`CUST-793`** |
| `Customer ID` | Codes such as `CG-12520`; contain no names but are **stable keys** linking directly to the public original on Kaggle. Three codes have lowercase prefixes (`Dp-13240`, `Co-12640`, `Dl-13600`) | Indirect identifier | **Medium–High** | **Replace all values with the same pseudonym set `CUST-001`…`CUST-793`** |
| `City`, `State` | 531 cities, 49 states | Regional geographic information | Low | Retain for market-region analysis; not individually identifying when separated from customer information |
| `Postal Code` | 631 postal codes | Geography at postal-code level | Low | Retain after restoring missing leading zeros |
| `Order ID` | Order codes containing no personal information | Transaction identifier | Very low | Retain |
| `Sales`, `Quantity`, `Discount`, `Profit` | Transaction figures | Financial information | Very low | Retain |

---

## 3. Treatment decisions

### 3.1. Pseudonymize `Customer Name` **and** `Customer ID`

**Decision:** replace values in **both columns** with pseudonyms `CUST-001` … `CUST-793`.

**Rationale and implementation:**

1. **Do not remove any columns.** Keep all 21 columns and their names to preserve the handoff agreement with Hiếu (regression) and Hoàng (dashboard). Customer-level grouping continues to work.
2. **Generate pseudonyms deterministically:** sort the 793 original `Customer ID` values in ascending order and assign `CUST-001`, `CUST-002`, … Anyone rerunning the notebook obtains the same result, enabling independent verification.
3. **Assign `Customer Name` the same code as its corresponding `Customer ID`**, preserving the one-to-one relationship between the columns (verified in notebook section 5.4.2).
4. **Why replace `Customer ID` as well as `Customer Name`?** `Customer ID` links back to the public original on Kaggle. If `CG-12520` were retained, anyone with the raw file could link `CUST-144` to the personal name, making the protection ineffective.
5. **Additional benefit:** this also resolves the formatting issues found in D2: three `Customer ID` codes with lowercase prefixes (43 rows), and 30 customer names that do not follow Title Case (346 rows), because their original values no longer appear in the cleaned file.

### 3.2. Retain `City`, `State`, `Postal Code`

Retain these fields for market-region analysis (question 3: which regions perform best) and Hoàng’s dashboard. At this level, they **do not individually identify a person**: state/city aggregates do not identify a specific individual. A sales-region map provides appropriate business information.

### 3.3. Mapping table

**Do not publish the original-to-pseudonym mapping** in the repository, submission or presentation. The team can recreate the mapping from the raw file whenever genuinely needed, for example to verify a specific business transaction with the company. This distinguishes pseudonymization for sharing from pseudonymization for analysis.

---

## 4. Safe sharing

| Sharing channel | Safety level | Action |
|---|---|---|
| Team repository (Git) | **Safe** | Include only `data_cleaned/superstore_clean.csv` (pseudonymized). `data_raw/Sample - Superstore.csv` contains personal names; the team must **not** push it to a public repository. If retention is required, use a separate private internal repository. |
| Instructor submission | **Use care** | Submit the pseudonymized version. If the instructor needs the raw file for comparison, send it separately with a note identifying the Kaggle source and educational purpose. |
| Power BI dashboard (Hoàng) | **Safe** | Use the pseudonymized file. **Do not** join the raw file to display personal names on the dashboard. |
| Regression notebook (Hiếu) | **Safe** | Use `Customer ID`/`Customer Name` only for grouping; **exclude** them from input features `X`, because they are identifiers rather than predictive information. |
| Presentation | **Safe** | Do not show customer personal names on slides. Use `CUST-nnn` pseudonyms when illustrating a specific customer. |

---

## 5. Handoff self-check

The following checks run in notebook 01 (sections 5.4.2 and 7.1) and were independently verified:

- [x] Every `Customer Name` matches `CUST-\d{3}`; no personal names remain
- [x] Every `Customer ID` matches `CUST-\d{3}`
- [x] Customer count remains **793**, with no lost or duplicated customers
- [x] The one-to-one relationship between `Customer ID` and `Customer Name` is preserved
- [x] No `Customer Name` string contains a space (original personal names always contain spaces)
- [x] No NaN values occur anywhere in the cleaned data
- [x] Row counts reconcile: 9,994 − 1 = 9,993

---

## 6. Boundaries and unresolved limitations

- **Pseudonymization protects identity fields, not behavior.** The data still allows customer purchase behavior to be inferred (timing, products and value). For a public purchase-behavior dataset, this limitation is unavoidable while retaining line-item detail.
- **Complete anonymity is not possible.** Regional, segment and order analysis requires preserving record structure. The team pseudonymizes **customer identity** while retaining transaction information.
- **`Order ID` contains no PII** and is retained. If the instructor requires stronger protection, it could also be replaced with pseudonyms using the same principle; inform the entire team first because this affects joins between project components.
- **This is an educational sample**, rather than actual customer data, so practical risk is much lower than for business data. The team nevertheless applies the same pseudonymization principles so the workflow can be reused.
