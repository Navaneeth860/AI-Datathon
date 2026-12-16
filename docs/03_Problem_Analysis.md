# 03 — Problem Analysis

## 1. What Problem Are We Solving?
Automated, transparent **Loan Approval & Credit Risk Assessment**: predicting whether a loan applicant should be approved or rejected based on demographic, financial, asset, and credit-history attributes—while explaining the key drivers behind each decision.

## 2. Why Does This Problem Exist & Who Experiences It?
- **Lenders / Banks / NBFCs:** Face high manual underwriting turnaround times, inconsistent human judgment, and financial losses from loan defaults.
- **Loan Applicants:** Experience opaque rejections without actionable feedback on what to improve (e.g., credit score, loan-to-income ratio, or collateral).

## 3. Shortcomings of Existing Approaches
- **Rule-Based Systems:** Rigid cutoffs miss multi-factor interactions (e.g., strong assets offsetting moderate income).
- **Black-Box ML Models:** High accuracy but zero explanation for loan officers or applicants.
- **Notebook-Only Hackathon Projects:** Models stay trapped in `.ipynb` or `.rmp` files with no usable front-end for non-technical loan officers.

## 4. What Distinguishes an Exceptional Submission?
1. Clean, reproducible RapidMiner `.rmp` workflow with **domain-engineered financial ratios**.
2. Honest, leakage-free comparison of **3 models** using **ROC-AUC, Precision, Recall, F1**.
3. **Working Track B Mendix App** where judges can test edge-case applicants live in 30 seconds.
