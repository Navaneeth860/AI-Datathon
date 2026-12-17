# Step 9: 5-Minute Demo Script & 8 Judge Q&As — Team DataDecode

**Target Demo Duration:** 4 min 30 sec – 5 min 00 sec (Demo Day: Friday, 18 Dec 2026, 10:00 AM IST)

---

## A. 5-Minute Demo Script

### 1. Introduction & Problem Statement (0:00 – 0:45) — *Slides 1–2*
> "Good morning, judges. We are **Team DataDecode**, and we built a **Credit Default Risk Prediction and Decision Support System** in Altair AI Studio (RapidMiner).  
> Manual loan underwriting is slow, while black-box models don't give loan officers actionable decisions. Importantly, our target `loan_status` (`1 = Default`, `0 = Non-Default`) measures **actual repayment risk**, not a bank's historical approval policy. So our system predicts default probability and maps it into three clear actions: **Approve**, **Review**, or **Reject**."

### 2. Dataset & Data Cleaning (0:45 – 1:45) — *Slides 3–4*
> "We used the Kaggle Credit Risk dataset: **32,581 rows** and **12 columns**, with **21.82% defaults** (giving a **78.13%** majority-class baseline).  
> In RapidMiner, we separated dataset-level cleaning from model-level preprocessing. We removed **165 exact duplicates**, **5 impossible ages above 100** (ages 123 and 144), and **2 impossible employment lengths** (123 years at ages 21 and 22)—removing **172 rows** to leave **32,409 clean rows**, while keeping valid high-income outliers. Crucially, missing values (`887` employment lengths, `3,094` interest rates) were **not** filled before splitting."

### 3. Leak-Free Methodology & Model Comparison (1:45 – 3:00) — *Slides 5–6*
> "We used **10-fold stratified cross-validation** (`seed = 42`, positive class = `1`), placing `Replace Missing Values` and `Group Models` strictly **inside** the Training subprocess so no validation-fold data ever leaks into training.  
> We compared three models on identical splits:  
> - **Logistic Regression (Baseline):** `85.68%` Accuracy, **`0.8693` AUC**, `0.1022` Brier score.  
> - **Random Forest (100 trees):** `92.90%` Accuracy, **`0.9111` AUC**, `97.20%` Precision, `69.54%` Recall, `0.0689` Brier.  
> - **Gradient Boosted Trees (100 trees, Winner):** **`93.26%` Accuracy**, **`0.9437` AUC**, `92.54%` Precision, **`75.25%` Recall**, **`0.8301` F1**, and lowest **Brier score (`0.0533`)**."

### 4. Decision Support, Honesty Checks & Live Demo (3:00 – 4:30) — *Slides 7–9*
> "Using our exploratory probability cutoffs on GBT out-of-fold predictions:  
> - **Approve (`p < 0.15`):** `23,560` applicants — only **`4.63%`** actually defaulted.  
> - **Review (`0.15 <= p < 0.50`):** `3,603` borderline applicants (`24.09%` default) routed to human officers.  
> - **Reject (`p >= 0.50`):** `5,246` applicants — **`97.75%`** actually defaulted.  
>  
> We also ran an **honesty ablation (`EXP-05`)**: since `loan_grade` and `loan_int_rate` reflect prior lender risk pricing, we dropped both and re-ran GBT—it still achieved **`0.8981` AUC**, proving it learns real borrower fundamentals.  
> *(Show RapidMiner `predictions.csv` for the 10 fictional applicants, and if Track B is open, show a 15-second live `Approve` vs. `Reject` test in the Mendix app!)*"

### 5. Conclusion (4:30 – 5:00) — *Slide 10*
> "To summarize: we delivered a reproducible, leak-free RapidMiner workflow (`0.9437` AUC), honest ablation and age-fairness checks, and an interactive decision-support prototype. Thank you—we're happy to take your questions."

---

## B. 8 Likely Judge Questions & Short Answers

1. **Why did you select this dataset?**  
   It has `32,581` rows with realistic data-quality issues (`165` duplicates, impossible ages/employment lengths, missing values) and benchmarks directly against peer-reviewed credit-scoring literature (Maurino, 2025; Lessmann et al., 2015).

2. **Why use cross-validation?**  
   A single train/test split can get lucky or unlucky. **10-fold stratified cross-validation** tests every single one of the `32,409` applicants once when unseen (Out-Of-Fold), giving a reliable, low-variance estimate while preserving the `21.87%` default rate in every fold.

3. **Why compare these three models?**  
   **Logistic Regression** (`0.8693` AUC) gives a simple, interpretable linear baseline; **Random Forest** (`0.9111` AUC) captures non-linear interactions via bagging; and **Gradient Boosted Trees** (`0.9437` AUC) sequentially corrects errors and consistently excels on tabular credit data.

4. **Why is recall important for default prediction?**  
   In lending, a False Negative (missing an actual defaulter) costs the bank the **loan principal**, whereas a False Positive only loses potential interest. GBT's **`75.25%` Recall** catches `5,334` of `7,088` defaulters—over `400` more than Random Forest (`69.54%`).

5. **What is data leakage?**  
   Data leakage happens when information from the test/validation set sneaks into training (e.g., imputing missing values across the whole dataset before splitting, or including target-derived features). We prevented preprocessing leakage using `Group Models` inside CV and tested feature leakage in `EXP-05` by dropping `loan_grade` and `loan_int_rate`.

6. **Why not use accuracy alone?**  
   Because `78.13%` of applicants are non-defaults—a dummy model that approves *everyone* gets `78.13%` accuracy while catching `0%` of defaulters. That's why we evaluate **AUC (`0.9437`)**, **Recall (`0.7525`)**, **Precision (`0.9254`)**, and **Brier score (`0.0533`)**.

7. **How does the three-category decision system work?**  
   Instead of a rigid binary cutoff, GBT's predicted default probability `p` routes low-risk applicants (`p < 0.15`, `4.63%` default rate) to **Approve**, borderline cases (`0.15 <= p < 0.50`, `24.09%` default rate) to **Review** by a loan officer, and high-risk cases (`p >= 0.50`, `97.75%` default rate) to **Reject**.

8. **What are the limitations of this model?**  
   First, the dataset is simulated and may not match real-world populations. Second, real lenders only observe repayment on accepted loans (historical selection bias). Third, `loan_grade` and `loan_int_rate` reflect prior lender pricing (`EXP-05` drops AUC from `0.9437` to `0.8981`). Fourth, our `0.15`/`0.50` cutoffs are exploratory (selected on OOF), and the Mendix app uses simplified Decision Tree rules rather than the full 100-tree GBT.
