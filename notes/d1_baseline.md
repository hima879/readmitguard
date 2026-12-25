# D1 Baseline — Logistic Regression
- Features: 2239 (median/constant imputed, numeric scaled, one-hot cat; fit on train only)
- Split: GroupShuffleSplit on patient_nbr → train 69519 / val 14911 / test 14913
- Target: 11.2% positive (binary: readmitted <30 days)
- Class imbalance: class_weight='balanced'
- Val ROC-AUC: 0.6363
- Precision@0.5: 0.172 | Recall@0.5: 0.543
- Next (D2): boosting + calibration + threshold tuning
