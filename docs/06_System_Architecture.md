# 06 — System Architecture

## Architecture Overview

```mermaid
flowchart TD
    A["1. Raw Loan Dataset (.csv)"] --> B["2. Altair AI Studio / RapidMiner 2609\nData Cleaning & Feature Engineering"]
    B --> C["3. Stratified Cross-Validation\n(Logistic Regression, Random Forest, GBT)"]
    C --> D["4. Model Evaluation & Exports\n(.rmp process, cleaned .csv, feature weights)"]
    D --> E{"5. Integration Bridge\n(Depends on RapidMiner License)"}
    E -- "Option A: AI Hub available" --> F["Altair AI Hub REST Endpoint"]
    E -- "Option B: Local Desktop Only" --> G["Lightweight Local Python/FastAPI\nScoring Service (127.0.0.1:8000)"]
    F --> H["6. Mendix Studio Pro 11.12.9\n(Microflow: Call REST -> Import Mapping)"]
    G --> H
    H --> I["7. Mendix Web UI\n(Applicant Form, Risk Tier & Explanation Dashboard)"]
```

## Component Responsibilities
1. **Altair AI Studio (RapidMiner `2609.0000.0002`) — Track A Analytical Engine:**
   - Reads raw CSV, handles missing values/outliers, creates engineered ratios (`Generate Attributes`), splits/cross-validates data, trains and compares 3 models, exports cleaned dataset and `.rmp` process.
2. **Integration Layer (Critical Compatibility Note):**
   - **Important:** Local desktop **Altair AI Studio** does **not** automatically expose a REST API by itself; REST deployment requires **Altair AI Hub / AI Cloud**.
   - **If AI Hub is unavailable on our educational/free license:** We export the validated model logic/pipeline to a tiny local **Python FastAPI** microservice (`POST /predict`) running on `localhost:8000`, which Mendix calls natively via **Call REST**! Both RapidMiner (Track A) and Mendix (Track B) remain 100% genuine and connected.
3. **Mendix Studio Pro (`11.12.9`) — Track B Interactive Application:**
   - Stores `LoanApplication` & `PredictionResult` in the Domain Model, collects applicant inputs on a Page, triggers a Microflow (`Call REST` + Import/Export JSON Mapping), and displays the Approval Decision, Confidence/Risk %, and Top Reasons.
