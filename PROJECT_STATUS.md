# Project Status — AI Datathon 2026 (Loan Approval)

**Last Updated:** 2026-12-16  
**Current Phase:** Phase 1 — Setup, Documentation & Beginner Guides (R-P-I-E-V)  
**Target Submission Deadline:** Thursday, 17 December 2026, 6:00 PM sharp  
**Demo Day:** Friday, 18 December 2026, 10:00 AM (CSBS Lab, 6th Floor, PJA Block)

---

## Completed Tasks
- [x] Workspace reconnaissance (`Notes` inspected; `EcoSphere` confirmed untouched).
- [x] Verified installed software: Altair AI Studio `2609.0000.0002` & Mendix Studio Pro `11.12.9`.
- [x] Extracted official Datathon requirements from BMSCE/Siemens flyer & email.
- [x] Listed Google Drive help folder (`Part1_Rapidminer.mov`, `Part2_Mendix.mp4`, `Part3_Mendix_demo.mp4`, `Siemens.pptx`).
- [x] Created separate `AI Datathon/` directory with `.gitignore`.

## In Progress
- [ ] Core Phase 1 documentation (`README.md`, `docs/`, `guides/RapidMiner_Beginner_Guide.pdf`, `guides/Mendix_Beginner_Guide.pdf`).

## Pending Tasks
- [ ] **Phase 2 (Track A):** Receive/confirm chosen Loan Approval dataset, run EDA & cleaning, build RapidMiner `.rmp` workflow comparing 3 models (Logistic Regression, Random Forest, Gradient Boosted Trees), export cleaned dataset & metrics.
- [ ] **Phase 3 (Track B):** Verify RapidMiner-to-Mendix integration (AI Hub REST vs. local Python FastAPI bridge / Mendix-native scoring), build Mendix 11.12.9 app (Domain Model, Input Form, Microflow, Risk & Explanation Dashboard).
- [ ] **Phase 4 (Validation & Demo):** End-to-end testing, 8–10 slide presentation (`TeamName_PPT`), 5-minute demo script & Q&A prep.

## Blockers / Open Inputs Needed from User
1. **Dataset file:** Provide the chosen CSV (or confirm Rank #1 `Loan Approval Prediction Dataset` — 4,269 rows × 13 cols).
2. **Team Name:** Needed for `TeamName_Process.rmp`, `TeamName_Dataset.csv`, and `TeamName_PPT.pptx`.
3. **RapidMiner License Check:** Confirm whether Altair AI Studio `2609.0000.0002` has AI Hub deployment access or is local desktop only.
4. **Live App Screenshots:** Capture real UI screenshots from Altair AI Studio and Mendix Studio Pro into `screenshots/rapidminer/` and `screenshots/mendix/` (AI cannot directly capture desktop GUI windows from the sandbox).

## Important Decisions
- **Workflow:** Strictly following R-P-I-E-V (Research → Plan → Implement → Explain → Verify).
- **Problem Domain:** Loan Approval Risk & Explainability (Track A: RapidMiner + Track B: Mendix).
- **Project Independence:** `EcoSphere` will not be modified under any circumstances.
