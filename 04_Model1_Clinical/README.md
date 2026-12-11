# Clinical1 Model Build

## Overview
* **What:** A clinical-only baseline binary classification model predicting two-year event status (`event_730`).
* **Why:** To establish a baseline benchmark using clinical and demographic features before evaluating whether adding genetic markers improves predictive performance.

## Outcome Definition (`event_730`)
* **Definition:** First recorded event on or before day 730.
* **Exclusion Criteria:** Patients censored before day 730 are excluded because their two-year outcome is unknown.

## Predictors & Leakage Prevention
* **Included Features:** Non-genetic patient characteristics and clinical variables selected for Clinical1.
* **Excluded Features:** All genetic and genomic markers.
* **Data Leakage Prevention:** Imputation, scaling, and other preprocessing steps are fit strictly on training data only before transforming validation/test folds.

## Methodology & Evaluation
* **Modeling Approach:** Prepare clinical predictors, fit a binary classification model, and evaluate performance on held-out data not used during training.
* **Evaluation Metrics:** ROC-AUC, sensitivity, specificity, and calibration.
* **Benchmarking:** Compare Clinical1 performance directly against subsequent models that incorporate genetic markers.

## Findings
* *Add baseline performance metrics (e.g., ROC-AUC, sensitivity, specificity) and key clinical predictor takeaways here.*

> **Caution:** Clinical1 is a baseline model for this dataset; its results do not establish causal effects or clinical usefulness.
