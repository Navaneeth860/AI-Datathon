# 07 — Data Analysis Strategy

## 1. Candidate Datasets (Top 3)
1. **Rank 1 (Recommended):** *Loan Approval Prediction Dataset* (`architsharma01` on Kaggle) — 4,269 rows, 13 columns (`cibil_score`, `income_annum`, `loan_amount`, `loan_term`, 4 asset values, `loan_status`).
2. **Rank 2:** *Credit Risk Dataset* (Kaggle) — 32,581 rows, 12 columns (`person_age`, `person_income`, `loan_intent`, `loan_grade`, `loan_int_rate`, `loan_status`).
3. **Rank 3:** *Dream Housing Finance Loan Prediction* (Kaggle) — 614 train rows, 13 columns (smaller sample size, widely overused).

## 2. Analytical Pipeline (Zero Data Leakage)
1. **Exploratory Data Analysis (EDA):** Check class balance, missing values, duplicates, impossible values (e.g., negative income/assets, extreme age), and target distribution.
2. **Preprocessing (Inside Training / CV Loop):**
   - Missing numeric values → Median imputation; missing categoricals → Mode / `"Unknown"`.
   - Categorical encoding (`Nominal to Numerical` in RapidMiner).
   - Normalization (`Normalize` with Z-score for Logistic Regression; not required for tree models).
3. **Domain Feature Engineering (`Generate Attributes`):**
   - `Loan_to_Income = loan_amount / (income_annum + 1)`
   - `Total_Assets = residential + commercial + luxury + bank`
   - `Asset_to_Loan = Total_Assets / (loan_amount + 1)`
4. **Model Comparison (Stratified 5-Fold or 10-Fold Cross-Validation):**
   - **Baseline:** Logistic Regression (interpretable linear benchmark).
   - **Model 2:** Random Forest (bagging ensemble, handles non-linearities).
   - **Model 3:** Gradient Boosted Trees (boosting ensemble, typically highest tabular ROC-AUC).
5. **Evaluation Metrics:**
   - **ROC-AUC** (primary ranking metric), **F1-Score**, **Precision**, **Recall**, and **Confusion Matrix** (especially False Positives = risky loans wrongly approved).
