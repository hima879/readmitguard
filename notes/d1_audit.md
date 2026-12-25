<<<<<<< HEAD
# D1 Audit — ReadmitGuard (25 Dec 2026)

- Shape: 101,766 rows × 50 cols (UCI Diabetes 130-US Hospitals)
- Target: binary `target = (readmitted == '<30')` → 11,357 positive / 90,409 negative (11.2% / 88.8%)
- Missing: weight 96.9%, medical_specialty 49.1%, payer_code 39.6%, race 2.2%, diag_3 1.4%
- Leakage / drop: encounter_id (unique), patient_nbr (repeat visits → group split),
  discharge_disposition_id {expired, hospice} rows, weight/payer_code/medical_specialty
- Surprise: 71,518 unique patients for 101,766 encounters (1.42 avg) → random split leaks patients
=======
# D1 Audit — ReadmitGuard (Fri 25 Dec 2026)

- **Shape:** 101,766 encounters × 50 columns (UCI Diabetes 130-US Hospitals).
- **Target:** binary `target = (readmitted == '<30')` → 11,357 positive (11.2%), 90,409 negative (88.8%). Heavily imbalanced → use `class_weight='balanced'` + ROC-AUC, not accuracy.
- **Missing:** `weight` 96.9% (drop), `medical_specialty` 49.1% (drop/bucket), `payer_code` 39.6% (drop/bucket), `race` 2.2%, `diag_3` 1.4%, `diag_2` 0.35%, `diag_1` 0.02% (impute).
- **Leakage:** drop `encounter_id`; `patient_nbr` repeats (71,518 patients / 101,766 encounters, 1.42 avg) → **group split by `patient_nbr`**, never random row split. Drop expired/hospice discharge codes (readmission impossible).
- **Surprise:** the repeat-patient trap — a random split would leak the same patient across train/test and inflate AUC.
>>>>>>> fb1607b319635454a9f2a668c0528d93245195dc
