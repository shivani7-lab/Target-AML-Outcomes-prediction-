# Model2: Clinical + Genetic Model Build

## Overview
* **What:** A combined clinical and genetic binary classification model predicting two-year event status (`event_730`).
* **Why:** To test whether adding genetic markers improves predictive performance beyond the `Clinical1` baseline.

## Outcome Definition (`event_730`)
* **Definition:** First recorded event on or before day 730.
* **Exclusion Criteria:** Patients censored before day 730 are excluded because their two-year outcome is unknown.

## Predictors & Leakage Prevention
* **Clinical Features:** All clinical and demographic variables included in `Clinical1`.
* **Genetic Markers:** Available genomic alterations such as `FLT3-ITD`, `NPM1`, `CEBPA`, `t(8;21)`, and `inv(16)`.
* **Data Leakage Prevention:** Imputation, scaling, and feature selection are fit strictly on training data only before transforming validation/test folds.

## Methodology & Evaluation
* **Modeling Approach:** Use the exact same data split, classification method, and evaluation process as `Clinical1` to ensure a direct, fair comparison.
* **Evaluation Metrics:** Compare ROC-AUC, sensitivity, specificity, and calibration against `Clinical1` to quantify the added value of genetic features.

## Findings
* *Add model comparison metrics (e.g., Clinical1 vs. Model2 ROC-AUC, sensitivity, specificity) and top contributing genetic markers here.*

> **Caution:** This comparison is exploratory; improved performance on this dataset does not by itself establish clinical usefulness or generalizability.
> 
