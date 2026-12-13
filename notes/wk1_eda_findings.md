# ReadmitGuard — Week 1 EDA Findings

## 1. Target Distribution
- **Raw:** NO (53.9%), >30 (34.9%), <30 (11.2%).
- **Binary Target:** Collapsed to `1` (<30 days) and `0` (NO + >30).
- **Imbalance:** ~11% positive class. Accuracy is misleading. We will rely on **PR-AUC** and **Threshold Tuning**.

## 2. Missing Values & Data Traps
- **`weight`** is 97% missing -> **Drop the column completely.**
- **`medical_specialty` (49%)** and **`payer_code` (40%)** -> Impute as `"Missing"` category.
- **`race` / `diag_1/2/3`** -> Tiny missingness, safe to drop those few rows.
- **`'?'` trap:** Handled during `read_csv` via `na_values="?"`.
- **`"None"` trap:** Handled via `keep_default_na=False` (preserves "test not done" as a valid category for A1C and glucose).

## 3. The Patient Leakage Trap
- **Encounters:** 101,766
- **Unique Patients:** 71,518
- **Max visits by one patient:** 40
- **Rule:** We MUST split the data by `patient_nbr` (Group Split) to prevent leakage. One patient's encounters must never span both train and test sets.

## 4. Next Steps
- **Cohort definition:** Drop hospice/expired patients (discharge codes 11, 13, 14, 19, 20, 21).
- **Feature Engineering:** Group ICD-9 codes, calculate prior utilization (`total_prior_visits`), and flags for insulin/med changes.
- **Baseline:** Logistic Regression on the leakage-safe split.