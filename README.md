
# Credit Card Fraud Detection: Imbalanced Classification Benchmark

An end-to-end, production-grade Machine Learning benchmark pipeline engineered to solve extreme class imbalance (0.17% fraud prevalence) on European credit card transactions using Cost-Sensitive XGBoost, Precision-Recall optimization, and asymmetric financial loss modeling.

---

##  Executive Summary

* **Dataset Source**: Credit Card Fraud Detection benchmark (`mlg-ulb/creditcardfraud`) featuring **284,807 transactions** across 2 days[cite: 11].
* **Target Imbalance**: 283,253 Legitimate transactions (99.83%) vs. 473 Fraudulent transactions (0.17%) post-deduplication[cite: 11].
* **Methodology**: Cost-sensitive tree learning (`scale_pos_weight = 599.48`) without synthetic oversampling noise, combined with financial cost-matrix threshold tuning[cite: 12, 14].
* **Key Performance Highlights**:
  * **PR-AUC (AUPRC)**: `0.7412` (vs. `0.0017` random no-skill baseline)[cite: 13, 14].
  * **ROC-AUC**: `0.9689`[cite: 13, 14].
  * **Fraud Recall**: `84.21%` (captures 80 out of 95 frauds at default 0.50 cutoff)[cite: 13].
  * **Monetary Risk Optimization**: Optimal cutoff at `0.5665` reduces expected dollar loss from `$5,080.00` to `$4,820.00`, saving **`$260.00`** on the test partition[cite: 14].

---

##  Architecture & Pipeline Overview

The pipeline follows a modular 5-phase structure designed to prevent data leakage and ensure cross-platform deployment[cite: 11, 12, 13, 14, 15]:
