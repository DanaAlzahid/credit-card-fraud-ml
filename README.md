
# Fraud Detection in Transactions (LightGBM + SHAP)

> Production-style fraud detector for card transactions with **time-aware evaluation**, **cost-based thresholding**, **explainability (SHAP)**, calibration checks, and **reproducible scoring**. Colab-ready.

<p align="left">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.10+-blue">
  <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-1.x-orange">
  <img alt="LightGBM" src="https://img.shields.io/badge/LightGBM-3.x-green">
  <img alt="License" src="https://img.shields.io/badge/License-MIT-lightgrey">
</p>

## TL;DR
- **Goal:** Flag likely fraudulent transactions while keeping false positives manageable.
- **Model:** LightGBM with imbalance handling (`scale_pos_weight`), compared to a Logistic Regression baseline.
- **Evaluation:** PR/ROC, **single operating threshold** (F1 and **cost-based**), confusion matrix at that threshold.
- **Explainability:** Global SHAP summary + local per-transaction reasons.
- **Calibration:** Brier + reliability bins; optional Platt/Isotonic if you need calibrated probabilities.
- **Status:** Working end-to-end. Numbers below reflect the current **uncalibrated** LightGBM run.

---

## Dataset
- **Source:** *Credit Card Fraud* (European cardholders, 2013, PCA-anonymized features).
- **Rows × Cols:** 284,807 × 31 (`Time`, `V1`…`V28`, `Amount`, `Class`).
- **Base rate:** ~0.17% fraud.
- **Target:** `Class` (1 = fraud, 0 = non-fraud).

> You can download via Kaggle 

---
## Data (manual download)

This project uses the **Credit Card Fraud** dataset from Kaggle.

1. Open the dataset page:  
   https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud
2. Sign in to Kaggle and accept the dataset terms if prompted.
3. Download the archive (`creditcardfraud.zip`) and extract `creditcard.csv`.
4. Place the file at: `data/creditcard.csv`.


---

## Results (current run)
**Ranking quality**
- **ROC-AUC:** 0.952  
- **PR-AUC (AP):** 0.391

**Chosen operating threshold:** **t = 1.000** (conservative, cost-aware)

**Confusion matrix @ t = 1.000** (rows = true `[Fraud, Non-fraud]`, cols = predicted)
