# D1 Baseline — Logistic Regression
- Features: 2239 (one-hot + median/constant imputed, fit on train)
- Class imbalance: class_weight='balanced' (11.2% positive)
- Val ROC-AUC: 0.6372
- Precision@0.5: 0.171 | Recall@0.5: 0.544
- Next (D2): boosting + calibration + threshold tuning
