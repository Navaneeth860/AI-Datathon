# 05 — Project Novelty

## Defensible Technical Novelty (Realistic for 1-Day Datathon)
1. **Financial Ratio Feature Engineering:** Deriving domain-grounded predictors (such as Loan-to-Income Ratio, Estimated Monthly EMI-to-Income / DTI proxy, and Total Asset Coverage) rather than feeding raw columns blindly.
2. **Leakage-Free Model Benchmarking in RapidMiner:** Comparing an interpretable linear baseline (Logistic Regression) against two tree ensembles (Random Forest, Gradient Boosted Trees) using Stratified Cross-Validation with preprocessing inside the validation loop.
3. **Decision + Reason Transparency in Mendix (Track B):** Turning raw model output into an actionable **Loan Officer & Applicant Dashboard** showing approval probability, risk tier (Low / Medium / High), and key positive/negative drivers.
