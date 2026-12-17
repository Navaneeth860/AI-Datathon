# Track B (Bonus): Mendix Studio Pro 11.12.9 — Click-by-Click Build Guide

> **Time Check:** Track A submission is due at **6:00 PM IST**. Only spend ~35–45 minutes on Track B, then finish **Step 9 (Demo Script)** and **Step 10 (Final Audit)** before 5:00 PM!  
> **Honesty Label:** This Mendix app implements **simplified decision rules** derived from our RapidMiner **Explanation Decision Tree** (`loan_percent_income`, `loan_grade`, `person_home_ownership`). It is a simplified interactive prototype and **does not** reproduce the full 100-tree Gradient Boosted Trees model.

---

## Step 1: Create the App (5 min)
1. Open **Mendix Studio Pro 11.12.9** → click **Create New App**.
2. Choose **Blank Web App** → name it `DataDecode_LoanRisk` → click **Create App**.
3. Wait ~30 sec for the project to load.

## Step 2: Create the Domain Model (8 min)
1. In **App Explorer** (left) → expand **MyFirstModule** → double-click **Domain model**.
2. From the **Toolbox** (right), drag **Entity** onto the canvas → double-click it → name it **`LoanApplication`** → click **OK**.
3. Double-click **`LoanApplication`** → under **Attributes**, click **New** for each:
   - `ApplicantName` — Type: **String**
   - `AnnualIncome` — Type: **Decimal**
   - `LoanAmount` — Type: **Decimal**
   - `LoanGrade` — Type: **String** *(enter A–G)*
   - `HomeOwnership` — Type: **String** *(enter OWN, MORTGAGE, RENT, OTHER)*
   - `LoanPercentIncome` — Type: **Decimal** *(calculated or entered, e.g. 0.15)*
   - `RiskCategory` — Type: **String** *(output: Low / Medium / High)*
   - `Decision` — Type: **String** *(output: Approve / Review / Reject)*
   - `Explanation` — Type: **String** *(Length: Unlimited)*
4. Click **OK** to save the entity.

## Step 3: Build the Microflow with Simplified Rules (12 min)
1. In **App Explorer** → right-click **MyFirstModule** → **Add microflow** → name it **`ACT_EvaluateRisk`**.
2. Drag **Parameter** from Toolbox onto the canvas → set Data type = **Object**, Entity = **`MyFirstModule.LoanApplication`**, Name = **`LoanApplication`**.
3. Drag **Change object** (`LoanApplication`) to calculate `LoanPercentIncome` (if `AnnualIncome > 0`):
   - Member: `LoanPercentIncome` → Value: `if $LoanApplication/AnnualIncome > 0 then $LoanApplication/LoanAmount / $LoanApplication/AnnualIncome else 0`
4. Drag a **Decision** (diamond) after it:
   - Caption: `High Risk?`
   - Expression:
     `$LoanApplication/LoanPercentIncome >= 0.30 or $LoanApplication/LoanGrade = 'D' or $LoanApplication/LoanGrade = 'E' or $LoanApplication/LoanGrade = 'F' or $LoanApplication/LoanGrade = 'G'`
   - **On `true` branch:** Drag **Change object** (`LoanApplication`, Commit = Yes, Refresh in client = Yes):
     - `RiskCategory` = `'High Risk'`
     - `Decision` = `'Reject'`
     - `Explanation` = `'Simplified Rule: Loan-to-income >= 30% (65.6% dataset default rate) or Grade D-G (59-98% default rate).'`
   - **On `false` branch:** Drag a second **Decision** (diamond):
     - Caption: `Medium Risk?`
     - Expression:
       `$LoanApplication/HomeOwnership = 'RENT' or $LoanApplication/HomeOwnership = 'OTHER' or $LoanApplication/LoanGrade = 'C' or $LoanApplication/LoanPercentIncome >= 0.20`
     - **On `true` branch:** Drag **Change object** (`LoanApplication`, Commit = Yes, Refresh in client = Yes):
       - `RiskCategory` = `'Medium Risk'`
       - `Decision` = `'Review'`
       - `Explanation` = `'Simplified Rule: Rent/Other housing (31.6% default), Grade C (20.8%), or Loan-to-income >= 20%.'`
     - **On `false` branch:** Drag **Change object** (`LoanApplication`, Commit = Yes, Refresh in client = Yes):
       - `RiskCategory` = `'Low Risk'`
       - `Decision` = `'Approve'`
       - `Explanation` = `'Simplified Rule: Grade A/B, Loan-to-income < 20%, and Own/Mortgage housing.'`
5. Connect all three Change Object outputs to **End event** (red circle).

## Step 4: Build the Home Page (10 min)
1. In **App Explorer** → double-click **Home_Web** (under **MyFirstModule**).
2. Add a **Title** widget: `DataDecode — Loan Default Risk Support (Simplified Rules)`.
3. Drag a **Data view** onto the page → **Data source**: Type = **Microflow** → click **New** (`DS_NewApplication`) → inside it, add **Create object** (`LoanApplication`) and return `$NewLoanApplication` at the End event.
4. Inside the Data View, drag **Text box** widgets for: `ApplicantName`, `AnnualIncome`, `LoanAmount`, `LoanGrade` *(placeholder: A-G)*, `HomeOwnership` *(placeholder: OWN / MORTGAGE / RENT / OTHER)*.
5. Drag a **Call microflow button** → select **`ACT_EvaluateRisk`** → label it **`Evaluate Risk`**.
6. Below the button (still inside the Data View), drag **Text** / **Text box (Editable: Never)** widgets for: `LoanPercentIncome`, `RiskCategory`, `Decision`, and `Explanation`.
7. Add a small note at the bottom: *"Note: Simplified rules from RapidMiner Explanation Decision Tree; does not reproduce the full 100-tree GBT model."*

## Step 5: Run Locally & Test (5 min)
1. Click **▶ Run Locally** (top bar) → click **View App** (`http://localhost:8080`).
2. Test two cases:
   - **Low Risk:** Income `100000`, Loan `10000`, Grade `A`, Home `OWN` → **`Approve`**
   - **High Risk:** Income `30000`, Loan `12000`, Grade `D`, Home `RENT` → **`Reject`**
3. Capture a screenshot into `screenshots/mendix/01_running_app.png`.
