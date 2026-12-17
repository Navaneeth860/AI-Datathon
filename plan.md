# Phase 2: Implementation Plan — AI Datathon 2026 (Track A)

**Project:** Credit Default Risk Prediction and Decision Support System  
**Date:** 2026-12-16  
**Target Internal Submission:** Thursday, 17 Dec 2026, 4:00 PM IST (Hard Deadline: 6:00 PM IST)  
**Status:** Plan Complete — Awaiting User Approval before Phase 3 (Implement)

---

## 1. Project & Output File Structure
We will keep `data/archive/credit_risk_dataset.csv` untouched and copy it to `data/raw/credit_risk_dataset.csv` (`TEAMNAME_Dataset.csv` for final submission).

```text
AI Datathon/
├── data/
│   ├── raw/                  # Raw copy: credit_risk_dataset.csv (32,581 rows)
│   └── clean/                # Cleaned export: credit_risk_cleaned.csv (32,409 rows)
├── rapidminer/
│   └── workflows/            # Step `.rmp` workflows + final TEAMNAME_Process.rmp
├── outputs/                  # Metrics CSVs, OOF predictions, importance, predictions.csv, logs
├── slides/                   # TEAMNAME_PPT.pptx (10 slides)
├── research.md
├── plan.md
├── PROGRESS.md
└── EXPERIMENT_LOG.md
```

---

## 2. Exact Operator Graph & Data Flow

### Workflow A — Dataset-Level Cleaning (`01_data_cleaning.rmp`)
1. `read_csv` — Load `data/raw/credit_risk_dataset.csv`.
2. `remove_duplicates` — Remove `165` exact duplicate rows (`32,416` remain).
3. `filter_examples` (Rule 1) — Keep `person_age <= 100` (removes `5` impossible rows with ages `123`, `144`).
4. `filter_examples` (Rule 2) — Keep `person_emp_length <= person_age - 14` OR missing `person_emp_length` (removes `2` impossible rows with `emp_length = 123` at ages `21`, `22`, while preserving the `895` missing values for fold-level imputation).
5. `write_csv` — Export `data/clean/credit_risk_cleaned.csv` (`32,409` rows × `12` columns).

*Decision Note:* We separate dataset-level cleaning (duplicates & impossible values) from model-level preprocessing so no missing-value statistics ever leak from validation folds into training folds. We do **not** recreate `loan_percent_income` because it already exists.

### Workflow B — 10-Fold Stratified Cross-Validation Template (`02_logreg.rmp`, `03_rf.rmp`, `04_gbt.rmp`, `05_tree_explain.rmp`)
1. `read_csv` — Load `data/clean/credit_risk_cleaned.csv`.
2. `numerical_to_binominal` — Convert `loan_status` (`0`/`1`) to binominal label, then `set_role` (`loan_status` → `label`, positive class = `1`).
3. `concurrency:cross_validation` (`number_of_folds = 10`, `sampling_type = stratified sampling`, `use_local_random_seed = true`, `local_random_seed = 42`):
   - **Training Subprocess (Left):**
     - `replace_missing_values` (default: average/median for numeric, mode for nominal — fitted *only* on the 9 training folds).
     - `nominal_to_numerical` (for `h2o:logistic_regression`, fitted *only* on training folds; tree models handle nominals natively).
     - Model learner (`h2o:logistic_regression`, `concurrency:parallel_random_forest`, `h2o:gradient_boosted_trees`, or `concurrency:parallel_decision_tree`).
     - `group_models` — Bundles the fitted preprocessing (`replace_missing_values` + optional `nominal_to_numerical`) with the trained model into one combined model (`mod`).
   - **Testing Subprocess (Right):**
     - `apply_model` — Applies the bundled preprocessing + model to the unseen validation fold (producing `prediction(loan_status)`, `confidence(0)`, `confidence(1)`).
     - `performance_binominal_classification` — Evaluates Accuracy, AUC, Precision (class `1`), Recall (class `1`), and Confusion Matrix.
4. **Exports Outside CV:**
   - `write_csv` on `test` output → `outputs/oof_<model>.csv` (out-of-fold predictions & `confidence(1)` for all `32,409` applicants).
   - `weight_by_information_gain` / model weights → `outputs/feature_importance.csv`.

---

## 3. Models & Key Parameter Settings

| Role | Exact Operator Key | Key Parameters | Purpose |
|---|---|---|---|
| **Model 1 (Baseline)** | `h2o:logistic_regression` | `family = binomial`, `solver = AUTO`, `standardize = true` | Interpretable linear baseline |
| **Model 2 (Ensemble)** | `concurrency:parallel_random_forest` | `number_of_trees = 100`, `criterion = gain_ratio`, `maximal_depth = 10`, `seed = 42` | Bagging benchmark (Lessmann et al., 2015) |
| **Model 3 (Boosting)** | `h2o:gradient_boosted_trees` | `number_of_trees = 100`, `max_depth = 5`, `learn_rate = 0.1`, `seed = 42` | Sequential boosting for tabular data |
| **Explanation Tree** | `concurrency:parallel_decision_tree` | `maximal_depth = 4`, `criterion = gain_ratio` | Human-readable rules for slides & Mendix (NOT a 4th competing model) |

*Note:* All 3 competing models use **identical 10-fold stratified splits (`seed = 42`)** and **positive class = `1` (Default)**.

---

## 4. Evaluation, Brier Score & Honesty Checks

1. **Metrics Reported for Every Model:**
   - **Accuracy** (compared against majority-class baseline = `78.13%`), **AUC**, **Precision (class 1)**, **Recall (class 1)**, **Confusion Matrix**, and **Brier Score** (`mean((p_default - y_true)^2)`, computed via Python from RapidMiner's exported `oof_*.csv` since RapidMiner does not natively print Brier score).
2. **Statistical Validation Checks:**
   - Verify each `oof_<model>.csv` has exactly `32,409` rows (every applicant scored once out-of-fold).
   - Verify `confidence(1)` corresponds to class `1` (default) and confusion matrices match exported predictions.
3. **Honesty Checks (Experiment Ablations):**
   - **Feature Leakage Check:** Train the selected final model *with* vs. *without* `loan_grade` and `loan_int_rate` (which may reflect prior lender risk pricing) and compare AUC/Recall.
   - **Age Fairness Check:** Inspect `person_age` importance and default rates across age groups; discuss fairness/bias limitations without claiming causality.
4. **Decision Support Tiers (Approve / Review / Reject):**
   - Map `confidence(1)` (predicted default probability) into 3 actionable tiers (`Approve`, `Review`, `Reject`).
   - Select cutoffs on OOF probabilities using a transparent risk-tolerance rule and report actual defaults, non-defaults, totals, and default % per tier—explicitly labeled **exploratory** if selected and evaluated on the same OOF set.
5. **Final Model Selection:** Chosen by balancing **AUC**, **Default Recall**, **Precision**, **Brier Score**, and **Practical Interpretability** (never Accuracy alone).

---

## 5. Experiment Sequence, Time Budget & Checkpoints

| Step | Task | Target Window | Checkpoint |
|---|---|---|---|
| Step 1–2 | Folder setup + `01_data_cleaning.rmp` | 16 Dec, 6:15–6:45 PM | Verify 32,409 rows & counts |
| Step 3–4 | `02_logreg.rmp`, `03_rf.rmp`, `04_gbt.rmp`, `05_tree_explain.rmp` | 16 Dec, 6:45–8:00 PM | Verify metrics & OOF CSVs |
| Step 5–6 | Brier scores, ablation checks, final merged `TEAMNAME_Process.rmp` + `predictions.csv` | 16 Dec, 8:00–9:30 PM | Clean rerun & reproducibility |
| Step 7 | Your GUI inspection & screenshots in Altair AI Studio | 17 Dec Morning | Confirm all `.rmp` open cleanly |
| Step 8–10 | `TEAMNAME_PPT.pptx` (10 slides), 5-min demo script, 8 Q&As, final audit | 17 Dec, 11:00 AM–3:30 PM | **4:00 PM Internal Target** (2 hr buffer before 6:00 PM!) |
| Track B (Optional) | Simplified Mendix 11.12.9 app (only if Track A is done by 1:00 PM on 17 Dec) | 17 Dec, 1:00–3:00 PM | Never delays Track A |

---

## 6. Technical Risks & Mitigations
- **Risk 1 (Slow Execution):** Core `logistic_regression` (MyKLR) can hang on 32k rows → *Mitigation:* Use `h2o:logistic_regression` and `concurrency:parallel_random_forest`.
- **Risk 2 (Missing Value / Nominal Errors in CV):** Unseen categories or missing values in test folds → *Mitigation:* Bundle `replace_missing_values` (+ `nominal_to_numerical`) inside `group_models` inside Training.
- **Risk 3 (XML Parameter Mismatch):** Batch mode warns on unknown XML parameters → *Mitigation:* Inspect logs after every batch run and fix immediately; fall back to GUI instructions if 3 attempts fail.
