# D1 Audit — ReadmitGuard (Fri 25 Dec 2026)

- **Shape:** 101,766 encounters × 50 columns (UCI Diabetes 130-US Hospitals).
- **Target:** binary `target = (readmitted == '<30')` → 11,357 positive (11.2%), 90,409 negative (88.8%). Heavily imbalanced → use `class_weight='balanced'` + ROC-AUC, not accuracy.
- **Missing:** `weight` 96.9% (drop), `medical_specialty` 49.1% (drop/bucket), `payer_code` 39.6% (drop/bucket), `race` 2.2%, `diag_3` 1.4%, `diag_2` 0.35%, `diag_1` 0.02% (impute).
- **Leakage:** drop `encounter_id`; `patient_nbr` repeats (71,518 patients / 101,766 encounters, 1.42 avg) → **group split by `patient_nbr`**, never random row split. Drop expired/hospice discharge codes (readmission impossible).
- **Surprise:** the repeat-patient trap — a random split would leak the same patient across train/test and inflate AUC.