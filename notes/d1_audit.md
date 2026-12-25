# D1 Audit — ReadmitGuard (25 Dec 2026)

- Shape: 101,766 rows × 50 cols (UCI Diabetes 130-US Hospitals)
- Target: binary `target = (readmitted == '<30')` → 11,357 positive / 90,409 negative (11.2% / 88.8%)
- Missing: weight 96.9%, medical_specialty 49.1%, payer_code 39.6%, race 2.2%, diag_3 1.4%
- Leakage / drop: encounter_id (unique), patient_nbr (repeat visits → group split),
  discharge_disposition_id {expired, hospice} rows, weight/payer_code/medical_specialty
- Surprise: 71,518 unique patients for 101,766 encounters (1.42 avg) → random split leaks patients