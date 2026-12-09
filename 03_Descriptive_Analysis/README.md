# Descriptive Analysis

## Overview
* **What:** Summarized cohort characteristics, clinical features, genetic markers, outcomes, and missing data.
* **Why:** To understand the dataset and identify patterns for later feature selection and modeling.

## Outcome Definition (`event_730`)
* **Definition:** First recorded event on or before day 730.
* **Cohort Breakdown ($N = 1,882$):**
  * **Known Status ($n = 1,817$):** 944 events vs. 873 no events by day 730.
  * **Censored ($n = 65$):** Censored early and excluded from the binary comparison.

## Methodology
* **Exploratory Methods:** Performed univariate distributions, missingness checks, event-rate comparisons, Spearman correlations, and genetic marker co-occurrence analysis.

## Tools & Environment
* **Language & Environment:** Python, Jupyter Notebook
* **Libraries:** `MySQLdb`, `pandas`, `NumPy`, `Matplotlib`, and `SciPy`

## Findings
* *Add key cohort trends, notable clinical/genetic associations, or missingness takeaways here.*

> **Caution:** Results are exploratory and unadjusted; they do not establish causation or independent predictive value.
