# Phase 1: Research Findings — AI Datathon 2026 (Track A)

**Project:** Credit Default Risk Prediction and Decision Support System  
**Date:** 2026-12-16  
**Status:** Research Complete — Awaiting User Approval before Phase 2 (`plan.md`)

---

## 1. Environment Verification
- **Installation Path:** `C:\Program Files\Rapidminer\AI Studio 2609.0000.0002`
- **Core Studio Version:** `rapidminer-studio-core-12.2.2.jar` (bundled JRE Java `17.0.21`, `win64`).
- **Batch Script:** `C:\Program Files\Rapidminer\AI Studio 2609.0000.0002\scripts\ai-studio-batch.bat`
- **Loaded Extensions (Verified from Batch Log):**
  - Core & Blending: `Blending 12.2.2`, `Concurrency 12.2.2`, `Modeling 12.2.2`, `Productivity 12.2.2`
  - Recommended Extensions: `H2O 11.0.3`, `Model Simulator 11.3.0`, `Advanced File Connectors 12.2.2`, `Python Extension Loader 11.0.2`, `Time Series 11.0.0`, `JDBC Connectors 12.2.2`
- **License Behavior:**
  - `AltairLicenseHandler` attempted `6200@localhost` (Altair License Manager) and logged `Error Code: 15 (Unable to connect to license server)`, then **automatically fell back to RapidMiner License** and executed cleanly.
  - Note: `C:\Users\Lenovo\.RapidMiner\rapidminer-studio-settings.cfg` was not present, which is non-fatal in headless fallback mode.

---

## 2. Batch Execution Syntax
- **Command:**
  ```powershell
  & "C:\Program Files\Rapidminer\AI Studio 2609.0000.0002\scripts\ai-studio-batch.bat" -f "<absolute_path_to_process.rmp>"
  ```
- **Input/Output Handling:** File paths are configured directly inside `read_csv` (`csv_file` parameter) and `write_csv` (`csv_file` parameter) operators in the `.rmp` XML.
- **Completion & Error Reporting:**
  - RapidMiner writes Java `INFO` / `WARNING` logs to stderr (so PowerShell may report exit code `1` on stderr output even when the process succeeds).
  - True completion is confirmed by stdout/stderr log lines:
    `INFO: Process <path> finished successfully after <ms>` and `INFO: Process finished successfully`.

---

## 3. Smoke-Test Evidence
- **Test Process:** `rapidminer/workflows/_smoke_test.rmp` (`Read CSV` → `Write CSV`)
- **Test Input:** `outputs/_smoke_in.csv` (3 data rows + 1 header = 4 lines)
- **Test Output:** `outputs/_smoke_out.csv` (3 data rows + 1 header = 4 lines, exact match)
- **Execution Time:** `266 ms` (`INFO: Process finished successfully`)
- **Conclusion:** Batch mode, `.rmp` XML parsing, CSV I/O, and license fallback are all verified working.

---

## 4. Available Operators & Exact Identifiers (Verified from Installed JARs)

| Purpose | Exact Operator Key (`class="..."`) | Source JAR |
|---|---|---|
| Read CSV | `read_csv` | `rapidminer-studio-core-12.2.2.jar` |
| Write CSV | `write_csv` | `rapidminer-studio-core-12.2.2.jar` |
| Remove Duplicates | `remove_duplicates` | `rapidminer-studio-core-12.2.2.jar` |
| Filter Examples | `filter_examples` | `rapidminer-studio-core-12.2.2.jar` |
| Select Attributes | `select_attributes` | `blending-12.2.2-all.jar` |
| Set Role (Label) | `set_role` | `blending-12.2.2-all.jar` |
| Missing Value Imputation | `replace_missing_values` / `universal_missing_value_handling` | `core-12.2.2` / `model_simulator-11.3.0` |
| Categorical Encoding | `nominal_to_numerical` / `one_hot_encoding` | `core-12.2.2` / `model_simulator-11.3.0` |
| Numeric → Binominal | `numerical_to_binominal` | `rapidminer-studio-core-12.2.2.jar` |
| Group Preprocessing + Model | `group_models` | `rapidminer-studio-core-12.2.2.jar` |
| 10-Fold Stratified CV | `concurrency:cross_validation` (`cross_validation`) | `concurrency-12.2.2-all.jar` |
| Logistic Regression | `h2o:logistic_regression` (fast GLM) / `logistic_regression` (MyKLR) | `h2o-11.0.3` / `core-12.2.2` |
| Random Forest | `concurrency:parallel_random_forest` / `random_forest` | `concurrency-12.2.2` / `core-12.2.2` |
| Gradient Boosted Trees | `h2o:gradient_boosted_trees` | `h2o-11.0.3-all.jar` |
| Explanation Decision Tree | `concurrency:parallel_decision_tree` / `decision_tree` | `concurrency-12.2.2` / `core-12.2.2` |
| Apply Model | `apply_model` | `rapidminer-studio-core-12.2.2.jar` |
| Binominal Performance | `performance_binominal_classification` | `rapidminer-studio-core-12.2.2.jar` |
| Attribute Importance / XAI | `weight_by_information_gain` / `explain_predictions` | `core-12.2.2` / `model_simulator-11.3.0` |

---

## 5. Dataset Profile (`data/archive/credit_risk_dataset.csv`)
- **Dimensions:** `32,581` rows × `12` columns (matches expected dimensions).
- **Target Variable (`loan_status`):**
  - `0` (Non-default): `25,473` (`78.1836%`)
  - `1` (Default, positive class): `7,108` (`21.8164%`) — matches Maurino (2025) (~21.8%).
  - Majority-class baseline accuracy: **`78.18%`** (raw) / **`78.13%`** (after cleaning).
- **Missing Values:**
  - `person_emp_length`: `895` missing (`2.75%`)
  - `loan_int_rate`: `3,116` missing (`9.56%`)
  - All other 10 attributes: `0` missing.
- **Exact Duplicate Rows:** `165` (matches Maurino 2025).
- **Categorical Columns:**
  - `person_home_ownership`: `RENT` (16,446), `MORTGAGE` (13,444), `OWN` (2,584), `OTHER` (107)
  - `loan_intent`: `EDUCATION` (6,453), `MEDICAL` (6,071), `VENTURE` (5,719), `PERSONAL` (5,521), `DEBTCONSOLIDATION` (5,212), `HOMEIMPROVEMENT` (3,605)
  - `loan_grade`: `A` (10,777), `B` (10,451), `C` (6,458), `D` (3,626), `E` (964), `F` (241), `G` (64)
  - `cb_person_default_on_file`: `N` (26,836), `Y` (5,745)
- **Numerical Ranges (Raw):**
  - `person_age`: `20` to `144` (median `26`)
  - `person_income`: `4,000` to `6,000,000` (median `55,000`)
  - `person_emp_length`: `0.0` to `123.0` (median `4.0`)
  - `loan_amnt`: `500` to `35,000` (median `8,000`)
  - `loan_int_rate`: `5.42` to `23.22` (median `10.99`)
  - `loan_percent_income`: `0.00` to `0.83` (median `0.15`)
  - `cb_person_cred_hist_length`: `2` to `30` (median `4`)

---

## 6. Data-Quality Findings & Quantified Cleaning Rules
1. **Exact Duplicates (`165` rows):** Remove via `remove_duplicates` → `32,416` rows remain.
2. **Impossible `person_age > 100` (`5` rows):** Ages `123` (2 rows) and `144` (3 rows) are biologically/actuarially impossible → remove.
3. **Impossible `person_emp_length > person_age - 14` (`2` rows):** `person_emp_length = 123.0` for `person_age = 21` and `22` → remove.
4. **Unusual-but-Valid Values Retained:** `person_income` up to `6,000,000` is skewed but plausible; not removed.
5. **Final Cleaned Dataset:** `32,409` rows (`25,321` non-default = `78.1295%`, `7,088` default = `21.8705%`).
6. **Minor Consistency Observation:** `loan_percent_income` differs from `loan_amnt / person_income` by `> 0.02` in `283` rows (max diff `0.0934`), likely from synthetic generation/rounding; preserved as-is without regenerating.

---

## 7. Technical Limitations & Prompt Contradictions
- **Dataset Location:** The dataset was provided at `data/archive/credit_risk_dataset.csv` rather than `data/raw/credit_risk_dataset.csv` (we will copy it to `data/raw/credit_risk_dataset.csv` in Phase 3 without modifying `data/archive/`).
- **Brier Score in RapidMiner:** `performance_binominal_classification` does not directly output Brier score in standard XML metrics; we will compute **Brier Score** deterministically from the exported out-of-fold probabilities (`outputs/oof_*.csv`) using Python and document it in `EXPERIMENT_LOG.md`.
- **Logistic Regression Variant:** Core `logistic_regression` uses `MyKLRLearner` (kernel-based, slow on 32k rows); `h2o:logistic_regression` (H2O GLM) is installed and far better suited for 32,409 rows × 10 folds.
- **No GUI Access:** Desktop GUI inspection and screenshots will be performed by you in Step 7.
