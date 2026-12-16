# 02 — Research and Literature Review

> **Note:** Only verified concepts from peer-reviewed literature (IEEE, Springer, Elsevier, arXiv) are summarized below. Numerical benchmarks from our own dataset will be recorded separately in `experiments/` during Phase 2.

## Key Themes in Credit Risk & Loan Approval Literature

### 1. From Linear Scorecards to Tree Ensembles
- **Traditional Approach:** Banking historically relied on **Logistic Regression** scorecards because coefficients are directly interpretable.
- **Modern ML:** Studies across IEEE and Springer consistently show that **Random Forest** (bagging) and **Gradient Boosted Trees / XGBoost** (sequential boosting) outperform linear baselines on structured tabular credit data by capturing non-linear interactions (e.g., high income combined with unstable employment or high Debt-to-Income ratio).

### 2. Evaluation Beyond Accuracy
- Loan approval and default datasets frequently exhibit **class imbalance** and **asymmetric misclassification costs** (approving a high-risk defaulter incurs direct principal loss, whereas rejecting a creditworthy applicant incurs opportunity cost).
- Literature recommends **ROC-AUC**, **Precision**, **Recall**, **F1-Score**, and **Confusion Matrix** analysis rather than Accuracy alone, alongside **Stratified k-Fold Cross-Validation** and **SMOTE** (applied strictly inside training folds).

### 3. Explainable AI (XAI) for Regulatory Compliance
- Financial regulations (such as **ECOA** in the US and **GDPR / EU AI Act**) mandate transparent **"adverse action" explanations** when credit is denied.
- **SHAP (SHapley Additive exPlanations)** and **LIME** are widely adopted in FinTech research to provide both **global** feature importance (which factors matter most overall) and **local** per-applicant explanations (why *this* applicant was approved or rejected).

## How Literature Shapes Our Implementation
1. **Baseline + Ensemble Comparison:** We include Logistic Regression as an interpretable baseline alongside Random Forest and Gradient Boosted Trees in RapidMiner.
2. **Leakage-Free Preprocessing:** All imputation, normalization, and oversampling happen strictly inside cross-validation / training splits.
3. **Explainability in Mendix:** Our Mendix app will display not just `Approved / Rejected`, but also risk probability and key contributing factors.
