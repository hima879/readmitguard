# D1 Audit — ReadmitGuard (25 Dec 2026)

- **Shape:** 101,766 encounters × 50 columns (UCI Diabetes 130-US Hospitals).
- **Target:** binary `target = (readmitted == '<30')` → 11,357 positive (11.2%), 90,409 negative (88.8%). Heavily imbalanced → `class_weight='balanced'` + ROC-AUC, not accuracy.
- **Missing:** `weight` 96.9% (drop), `medical_specialty` 49.1% (drop/bucket), `payer_code` 39.6% (drop/bucket), `race` 2.2%, `diag_3` 1.4%, `diag_2` 0.35%, `diag_1` 0.02% (impute).
- **Leakage / drop:** `encounter_id` (unique per row); `patient_nbr` repeats (71,518 patients / 101,766 encounters, 1.42 avg) → **group split by `patient_nbr`**, never random row split; expired/hospice discharge codes (11,13,14,19,20,21) — 2,423 rows dropped; `weight`, `payer_code`, `medical_specialty` sparse; raw `readmitted` column dropped from X.
- **Surprise:** the repeat-patient trap — a random split would leak the same patient across train/test and inflate AUC.
- **Splits:** GroupShuffleSplit on `patient_nbr` → train 69,519 / val 14,911 / test 14,913. Post-clean: 99,343 rows × 43 raw features.
