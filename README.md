# AI Datathon 2026 — Explainable Loan Approval & Credit Risk System

**Event:** AI Datathon 2026 (Dept. of CSBS, BMSCE in cooperation with Siemens)  
**Track A (Required):** Altair AI Studio / RapidMiner (`2609.0000.0002`)  
**Track B (Bonus):** Mendix Studio Pro (`11.12.9`) Low-Code Application  
**Methodology:** R-P-I-E-V (Research → Plan → Implement → Explain → Verify)

---

## 1. Problem Statement
Financial institutions evaluate thousands of loan applications where manual underwriting is slow, inconsistent, and prone to human bias, while opaque "black-box" Machine Learning models fail regulatory explainability requirements (such as adverse-action reason codes under ECOA/GDPR). We build an end-to-end **Loan Approval & Risk Assessment** pipeline that cleans real applicant data, compares multiple validated ML models in **Altair AI Studio (RapidMiner)**, and delivers transparent, actionable approval decisions through an interactive **Mendix** low-code web application.

## 2. Proposed Solution & Project Novelty
- **Domain-Engineered Financial Ratios:** Beyond raw inputs, we engineer **Debt-to-Income (DTI)**, **Loan-to-Income**, and **Asset Coverage** ratios to capture repayment capacity.
- **Rigorous Baseline-to-Ensemble Comparison:** Compare an interpretable **Logistic Regression** baseline against **Random Forest** and **Gradient Boosted Trees** using **Stratified Cross-Validation** with strict **no-data-leakage** preprocessing.
- **Explainable Decisions (XAI):** Surface top risk/approval drivers for every applicant so loan officers and applicants see *why* a decision was made—not just a binary `Approved`/`Rejected` label.
- **Interactive Mendix App (Track B):** A low-code applicant & loan-officer interface for live risk evaluation and portfolio insights.

## 3. System Architecture

```mermaid
flowchart LR
    A["Raw Loan Dataset (CSV)"] --> B["Altair AI Studio / RapidMiner\n(Cleaning, Feature Eng., 3-Model CV)"]
    B --> C["Cleaned Dataset (CSV)\n& Trained Process (.rmp)"]
    B --> D["Model Evaluation Metrics\n(ROC-AUC, F1, Confusion Matrix)"]
    C --> E["Integration Layer\n(AI Hub REST API or Local Python Bridge)"]
    E --> F["Mendix 11.12.9 App\n(Input Form, Microflow, Risk Dashboard)"]
```

## 4. Repository Structure

```text
AI Datathon/
├── README.md
├── PROJECT_STATUS.md
├── .gitignore
├── docs/          # Research, architecture, data strategy, roadmap, references
├── guides/        # RapidMiner_Beginner_Guide.pdf & Mendix_Beginner_Guide.pdf
├── data/          # Raw and cleaned datasets (added in Phase 2)
├── rapidminer/    # RapidMiner .rmp process & exported results (Phase 2)
├── mendix/        # Mendix app documentation & integration notes (Phase 3)
└── screenshots/   # Real application screenshots captured during build
```

## 5. Submission Checklist (Due: 17 Dec 2026, 6:00 PM)
- [ ] `TeamName_Process.rmp` — RapidMiner / AI Studio workflow
- [ ] `TeamName_Dataset.csv` — Raw + cleaned dataset
- [ ] `TeamName_PPT.pptx` — 8–10 slides (problem, cleaning, models, results, insights)
- [ ] Track B Bonus — Working Mendix app link / live demo

## 6. Documentation Index
- [Project Overview](docs/00_Project_Overview.md)
- [Datathon Requirements](docs/01_Datathon_Requirements.md)
- [Research & Literature Review](docs/02_Research_and_Literature_Review.md)
- [Problem Analysis](docs/03_Problem_Analysis.md)
- [System Architecture](docs/06_System_Architecture.md)
- [Data Analysis Strategy](docs/07_Data_Analysis_Strategy.md)
- [Implementation Roadmap](docs/11_Implementation_Roadmap.md)
- [References](docs/references.md)
