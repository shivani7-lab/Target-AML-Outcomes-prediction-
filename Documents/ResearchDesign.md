# Research Design
**INFO-I501 Introduction to Informatics, Fall 2026 — Group 04**

---

## Research Question
Among children with AML, how well can clinical and demographic features predict a first event within 730 days of diagnosis, and does adding genetic markers improve prediction?
> **Event Definition:** A first event is defined as relapse, induction failure, death, death without remission, or a second malignant neoplasm.

---

## Hypotheses
* **Null Hypothesis (H0):** Adding genetic markers does not improve Model 2’s predictive performance over Model 1.
* **Alternative Hypothesis (H1):** Adding genetic markers improves Model 2’s predictive performance over Model 1, measured primarily by area under the ROC curve (AUC).
* **Statistical Comparison:** To be updated

---

## Data Source & Construction
* **Source:** National Cancer Institute (NCI) Genomic Data Commons (GDC), TARGET-AML project (open-access data).
* **Data Integration:** Five TARGET-AML clinical spreadsheets were merged in MySQL to create one unified record per child.
* **Outcome Validation:** GDC `clinical.tsv` and `follow_up.tsv` files were cross-referenced to validate event and follow-up timing.
* **Analysis Table:** `aml_model_table` in the group MySQL database ($N = 1,882$ children after exclusions).

---

## Outcome Definition (`event_730`)
The binary outcome, `event_730`, indicates whether a first event occurred on or before day 730 post-diagnosis.

| Value | Meaning |
| :--- | :--- |
| `1` | First event occurred on or before day 730 |
| `0` | Follow-up reached at least day 730 without a first event |
| `Missing` | Follow-up ended before day 730 without an observed first event (two-year status unknown) |

---

## Cohort Derivation

| Cohort Step | Children ($n$) |
| :--- | ---: |
| Patient IDs in source spreadsheets | 2,144 |
| Removed IDs with no clinical data | −30 |
| Removed duplicate TARGET-21 copies of TARGET-20 children | −22 |
| Removed APL cases (`AAML0631` trial or FAB M3) | −73 |
| Removed patients aged 18 or older | −137 |
| **Final analysis table (`aml_model_table`)** | **1,882** |
| **Known two-year outcome (primary binary-analysis cohort)** | **1,817** |
| — Event by day 730 (`event_730 = 1`) | 944 (52.0%) |
| — No event by day 730 (`event_730 = 0`) | 873 (48.0%) |
| **Censored before day 730 (excluded from primary binary cohort)** | **65** |

> **Censoring Rule:** The 65 children censored prior to day 730 are excluded from the primary binary analysis because their two-year outcome is unknown; they are **not** classified as "no event."

---

## Predictors

| Model | Included Predictors |
| :--- | :--- |
| **Model 1 — Clinical** | Age, sex, race, ethnicity, white blood cell count (WBC), bone marrow blast percentage, and peripheral blood blast percentage |
| **Model 2 — Clinical + Genetic** | All Model 1 predictors **plus** `FLT3-ITD`, `NPM1`, `CEBPA`, `t(8;21)`, and `inv(16)` |

* **Reference & Stratification Variables:** CNS disease is retained for descriptive reference but excluded from model predictors. Clinical trial membership is used to examine cohort differences and support cross-trial validation.

---

## Analysis Plan

1. **Describe the cohort and data quality.**
   Summarize predictor distributions, missingness rates, and event rates across relevant clinical and demographic subgroups.

2. **Prepare predictors without data leakage.**
   Encode categorical variables and impute missing values using parameters learned strictly from training folds. Evaluate a log transformation for skewed WBC and a nonlinear representation for age.

3. **Build and compare classification models.**
   * **Primary Model:** Fit logistic regression classifiers for both Model 1 and Model 2.
   * **Secondary Analysis:** Evaluate a decision tree classifier as a secondary comparator.
   * **Feature Selection:** Apply recursive feature elimination (RFE), if used, strictly within the training portion of each validation fold.

4. **Validate and evaluate performance.**
   Evaluate Model 1 and Model 2 on identical validation splits. Report ROC-AUC, balanced accuracy, sensitivity, specificity, and calibration alongside a majority-class baseline, including 95% confidence intervals for individual metrics and paired AUC differences.

5. **Run sensitivity analyses.**
   * TO be updated

---

## Limitations
*=ope of Inference:** Models are built for research and educational evaluation; findings do not establish causal mechanisms or immediate clinical utility.
