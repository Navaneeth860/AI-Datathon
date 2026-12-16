# 00 — Project Overview

## Project Title
**Explainable Loan Approval & Credit Risk Assessment System**

## Executive Summary
Built for **AI Datathon 2026** (Dept. of CSBS, BMSCE & Siemens), this project addresses the **Loan Approval** problem statement using **Altair AI Studio (RapidMiner `2609.0000.0002`)** for Track A and **Mendix Studio Pro (`11.12.9`)** for Track B (Bonus).

## Core Objectives
1. **Clean & Engineer Financial Data:** Handle missing values, outliers, and class imbalance without data leakage, and derive domain-specific ratios (Debt-to-Income, Loan-to-Income, Asset Coverage).
2. **Train & Compare 3 Models Rigorously:** Benchmark a linear baseline (**Logistic Regression**) against tree ensembles (**Random Forest**, **Gradient Boosted Trees**) using Stratified Cross-Validation.
3. **Deliver Explainable Decisions:** Surface feature contributions so applicants and loan officers understand *why* a loan is approved or rejected.
4. **Ship a Mendix Low-Code App (Track B):** Provide an interactive form and risk dashboard where judges can enter applicant details live during the 5-minute demo.

## Distinction Between Facts & Planned Work
- **Verified Facts:** Official flyer/email deadlines (17 Dec 6:00 PM submission, 18 Dec 10:00 AM demo), installed software versions, and literature principles.
- **Planned Work (Pending Dataset):** Exact feature engineering formulas, model metrics (ROC-AUC, F1), and Mendix entity attributes will be finalized once the dataset CSV is loaded in Phase 2.
