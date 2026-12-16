# 01 — Datathon Requirements & Judging Strategy

## Official Event Details (Verified from BMSCE / Siemens Materials)
- **Event:** AI Datathon 2026 — *"Explore data. Build models. Ship an app."*
- **Organizers:** Dept. of Computer Science and Business Systems (CSBS), BMSCE, with software tools & prizes supported by **Siemens**.
- **Team Size:** 2–3 students.
- **Submission Deadline:** **Thursday, 17 December 2026, 6:00 PM sharp** (late submissions not evaluated).
- **Demo Day:** **Friday, 18 December 2026, 10:00 AM**, CSBS Lab, 6th Floor, PJA Block (**5-minute demo** per team).

## Tracks & Deliverables
| Track | Requirement | Deliverable & Naming (`TeamName_FileType`) |
|---|---|---|
| **Track A (Required)** | Siemens ICX (Altair AI Studio / RapidMiner): Clean a real dataset, train & compare 2–3 models, explain what the data says. | `TeamName_Process.rmp` + `TeamName_Dataset.csv` (raw & cleaned) |
| **Presentation (Required)** | 8–10 slides covering problem, data cleaning, models compared, results, and key insights. | `TeamName_PPT.pptx` or `.pdf` |
| **Track B (Bonus)** | Mendix Low-Code App: Turn insights into a simple interactive app (enter values, see result). | Link / live demo of Mendix app |

## Judging Strategy
| What Judges Look For | How We Demonstrate It | Common Mistake to Avoid |
|---|---|---|
| **Data Cleaning Rigor** | Documented before/after missing counts, outlier handling, no data leakage (impute/scale inside CV). | Imputing/SMOTE-ing *before* train/test split (causes leakage). |
| **Model Comparison** | Compare 3 models (Baseline Logistic Regression + Random Forest + Gradient Boosted Trees) using ROC-AUC, F1, Confusion Matrix. | Reporting only Accuracy on imbalanced data. |
| **Actionable Insights** | Top risk drivers + concrete business recommendations (e.g., CIBIL / DTI thresholds). | Showing raw RapidMiner tables without business interpretation. |
| **Track B Integration** | Live Mendix form predicting risk for a new applicant in real time during the 5-min demo. | Building a static Mendix UI with hardcoded/fake predictions. |
