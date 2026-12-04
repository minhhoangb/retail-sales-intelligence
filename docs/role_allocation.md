# Team role allocation – Retail Sales Intelligence (DHV301)

Roles specified in the assignment (overlap is allowed): Project lead / problem framing, Data preparation lead, EDA and visualization lead, BI dashboard lead. All team members must understand the project's full logic and participate in the presentation.

| Member | Role | Responsibilities | Deliverables | Status |
|---|---|---|---|:---:|
| **Hưng** | Data preparation lead & EDA lead | Data cleaning (D1–D8), descriptive statistics & exploratory data analysis (D9–D14), answers to Q1–Q4 | `notebooks/01_data_cleaning_eda.ipynb`, `data_cleaned/superstore_clean.csv`, `docs/data_dictionary.md`, `reports/eda_insights.md` | **Complete** |
| **Hiếu** | Machine Learning / Regression lead | Build linear regression models (M1–M10), check assumptions & residuals, answer Q5 | `notebooks/02_linear_regression.ipynb`, `docs/assumptions_limitations.md` (section 5) | **Complete** |
| **Hoàng** | BI dashboard lead & Project lead | Build the Power BI data model and DAX measures, design the 3-page dashboard, document KPIs | `pbix/RetailSales.pbip`, `pbix/RetailSales.pbix`, `docs/kpi_dax_notes.md`, `docs/kpi_validation.csv`, `screenshots/` | **Technical work complete; awaiting team confirmation** |

---

## Remaining shared confirmations

The notebooks and data have been rerun independently through commands on the same machine; execution on another member's machine and receipt of the handover have not been confirmed. The team needs to conduct the dashboard's 10-second message test, rehearse the 8–10-minute presentation, and cross-check each member's AI declaration. Technical verification details: [final_qa.md](final_qa.md).

## Hiếu's task progress tracker (M1 – M10)

| ID | Task | Output | Status |
| :---: | :--- | :--- | :---: |
| **M1** | Confirm regression type: focus on multiple regression, compare with simple regression | Recorded at the start of `02_linear_regression.ipynb` | ✅ Complete |
| **M2** | Select target $Y$ (`Sales`) and inputs $X$ (exclude leakage variables and identifiers) | Variable table with rationale in section 1 of notebook 02 | ✅ Complete |
| **M3** | Split Train/Test by `Order ID` (GroupShuffleSplit, 80:20, `random_state=42`) | Splitting code in section 2 of notebook 02 | ✅ Complete |
| **M4** | Build the DummyRegressor baseline (Train mean) | Code & results in section 3 of notebook 02 | ✅ Complete |
| **M5** | Train linear regression with a Pipeline (OneHotEncoder fitted only on Train) | Pipeline in section 4 of notebook 02 | ✅ Complete |
| **M6** | Evaluate on the test set using MAE, RMSE, R² (compare Baseline vs Simple vs Multiple) | Comparison table in section 5 of notebook 02 | ✅ Complete |
| **M7** | Actual vs Predicted plot, residual plot, residual distribution & outlier checks | 3 plots in section 6 of notebook 02, plus the log1p extension | ✅ Complete |
| **M8** | Interpret regression coefficients in business language ("is associated with") | Coefficient table in section 7 of notebook 02 | ✅ Complete |
| **M9** | Answer Question 5; conclude and state model limitations explicitly | Section 8 of notebook 02, `assumptions_limitations.md`, `README.md` | ✅ Complete |
| **M10** | Rerun everything on Hưng's clean file (`superstore_clean.csv`) using Restart & Run All | Notebook 02 executed fully without errors | ✅ Complete |
