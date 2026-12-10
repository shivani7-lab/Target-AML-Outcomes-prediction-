# TARGET-AML 2-Year Outcome Prediction & Model Comparison
 
---

## 1. Overview
This notebook implements a end-to-end machine learning pipeline to evaluate whether adding five baseline diagnostic genetic markers to five routine baseline clinical variables improves prediction of a **first adverse event within two years (`730` days)** of diagnosis (`event_2y`) in pediatric Acute Myeloid Leukemia (AML).

The notebook covers:
1. **Model 1 (Clinical Only):** Baseline clinical and laboratory predictors (`6` encoded features).
2. **Model 2 (Clinical + Genetics):** Baseline clinical predictors combined with five diagnostic molecular/cytogenetic markers (`21` encoded features).
3. **Model Comparison & Statistical Validation:** Side-by-side held-out test evaluation against a majority-class benchmark, paired bootstrap 95% confidence intervals, ROC curve comparisons, and confusion matrices.

---

## 2. Dataset & Cohort Summary
* **Source Table:** `aml_model_table` in the group MySQL database (`I501_Fall2026_rshirad_group04_db`), built from NCI GDC TARGET-AML clinical trial data (`AAML03P1`, `AAML0531`, `AAML1031`, `CCG2961`; APL/FAB M3 and patients aged $\ge 18$ years excluded).
* **Total Rows in `aml_model_table`:** `1,882`
* **Early-Censored Before Day 730:** `65` (excluded from primary modeling; reserved for sensitivity analysis)
* **Primary Modeling Cohort (`event_2y` defined):** **`1,817` patients**
  * **Event within 2 years (`1`):** `944` (`52.0%`)
  * **No event within 2 years (`0`):** `873` (`48.0%`)
* **Stratified Train / Test Split (80% / 20%):**
  * **Training Set:** `1,453` patients (`755` Event / `698` No Event)
  * **Held-Out Test Set:** `364` patients (`189` Event / `175` No Event) — locked away untouched until final evaluation.

---

## 3. Predictor Variables
* **Baseline Clinical Features (5):**
  * `age_days` (continuous)
  * `gender` (categorical: Female / Male)
  * `wbc_10e3_per_ul` (continuous)
  * `marrow_blast_pct` (continuous)
  * `pb_blast_pct` (continuous)
* **Diagnostic Genetic Markers (5):**
  * `flt3_itd`, `npm1_mutation`, `cebpa_mutation`, `t8_21`, `inv16` (mapped to `Negative`, `Positive`, and explicit `Missing`, then one-hot encoded)

---

## 4. Pipeline Architecture (17 Sequential Cells)
1. **Environment & Database Connection (Cells 1–2):** Imports libraries and connects to MySQL using interactive `getpass()` credentials (no hardcoded passwords).
2. **Cohort Verification & Trial Crosstab (Cells 3–4):** Confirms the `1,882` total / `1,817` primary / `65` early-censored breakdown across trials and verifies `event_730` vs. `event_2y`.
3. **Leak-Free Split & Preprocessing (Cells 5–8):** Performs a stratified 80/20 split, generates training-set EDA distributions and missingness plots, imputes continuous gaps strictly using training-set medians (`age_days = 3262.0`, `wbc_10e3_per_ul = 28.5`, `marrow_blast_pct = 69.1`, `pb_blast_pct = 44.0`), and encodes features (`6` Clinical vs. `21` Clinical + Genetics).
4. **Baseline 5-Fold Stratified Cross-Validation (Cells 9–10):** Evaluates Decision Tree, Logistic Regression (with `StandardScaler`), and Random Forest before tuning.
5. **RFE & `GridSearchCV` Hyperparameter Tuning (Cells 11–13):** Wraps `RFE` and each classifier inside a `Pipeline` so feature selection and scaling occur strictly inside each training fold.
6. **Held-Out Test Evaluation & Paired Bootstrap (Cells 14–16):** Evaluates all six tuned models plus a Majority-Class benchmark on the `364` test patients and computes `1,000`-iteration paired bootstrap 95% confidence intervals for AUROC and Balanced Accuracy gains.
7. **Visualizations (Cell 17):** Generates overlaid Held-Out Test ROC Curves and a 3-panel Confusion Matrix figure for the Clinical + Genetics models.

---

## 5. Key Results (Held-Out Test Set, `n = 364`)

| Feature Set | Model | Balanced Accuracy | AUROC | Accuracy | Precision | Recall | F1 Score |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Benchmark** | Majority Class | 0.5000 | 0.5000 | 0.5192 | 0.5192 | 1.0000 | 0.6835 |
| **Clinical Only** | Decision Tree | 0.5733 | 0.5634 | 0.5769 | 0.5806 | 0.6667 | 0.6207 |
| **Clinical Only** | Logistic Regression | 0.5418 | 0.5650 | 0.5440 | 0.5567 | 0.5979 | 0.5765 |
| **Clinical Only** | Random Forest | 0.5720 | 0.5907 | 0.5742 | 0.5833 | 0.6296 | 0.6056 |
| **Clinical + Genetics** | Decision Tree | 0.5931 | 0.6381 | 0.6016 | 0.5833 | 0.8148 | 0.6799 |
| **Clinical + Genetics** | Logistic Regression | 0.6171 | 0.6509 | 0.6209 | 0.6164 | 0.7143 | 0.6618 |
| **Clinical + Genetics** | **Random Forest** | **0.6197** | **0.6558** | **0.6264** | **0.6073** | **0.7937** | **0.6881** |

### Paired Bootstrap 95% Confidence Intervals (1,000 Resamples)
* **Logistic Regression:** AUROC Gain = **`+0.0859`** (`95% CI: [0.0281, 0.1443]`) · Bal. Acc. Gain = **`+0.0753`** (`95% CI: [0.0130, 0.1357]`)
* **Decision Tree:** AUROC Gain = **`+0.0747`** (`95% CI: [0.0107, 0.1430]`) · Bal. Acc. Gain = `+0.0198` (`95% CI: [-0.0458, 0.0833]`)
* **Random Forest:** AUROC Gain = **`+0.0651`** (`95% CI: [0.0136, 0.1230]`) · Bal. Acc. Gain = `+0.0477` (`95% CI: [-0.0088, 0.1053]`)

---

## 6. How to Run
1. **Requirements:** Python 3.9+, `numpy`, `pandas`, `scikit-learn`, `matplotlib`, `mysql-connector-python` (or `PyMySQL` / `MySQLdb`), and access to the IU MySQL server (`I501_Fall2026_rshirad_group04_db`).
2. **Execution:** Open `TARGET_AML_modeling_Srujini.ipynb` in JupyterLab / JupyterHub, run cells sequentially from **Cell 1 to Cell 17**, and enter your MySQL username and password when prompted in Cell 2.