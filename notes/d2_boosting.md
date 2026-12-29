# D2 — Boosting + Calibration + Threshold Tuning
Date: Mon 28 Dec 2026 | Model: HistGradientBoostingClassifier + isotonic calibration

## Result
- Raw boosting (max_iter=300, lr=0.05, min_samples_leaf=20): val AUC **0.6444** (vs D1 logistic 0.6363, **+0.0081**)
- Calibrated (isotonic, cv=3): val AUC **0.6484**, Brier **0.0993** (raw Brier 0.0995)
- Default 0.5 threshold is useless here: R@0.5 = 0.009 (imbalanced 11% positives → calibrated probabilities rarely exceed 0.5)

## Threshold (chosen on val)
- Best F1: thr **0.14** → P 0.205 | R 0.387 | F1 0.268
- **Chosen (clinical, recall ≥ 0.60): thr 0.11** → P 0.170 | R 0.606 | F1 0.266
- Rationale: F1 is essentially tied (0.266 vs 0.268); in readmission screening, missing a real case costs more than a false alarm, so we hold recall at 60%.

## Artifacts
- models/readmitguard_calibrated_isotonic.pkl (chosen model)
- models/readmitguard_hgb_raw.pkl (raw booster for SHAP in D3)
- models/d2_metadata.json (AUC, Brier, thresholds, split sizes)

## Next (D3)
- SHAP on raw booster (global + local explanation)
- Honest final evaluation on **test set** (untouched until now)
- Ship p1-final tag
