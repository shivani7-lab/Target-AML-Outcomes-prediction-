# Filter Feature Selection

## Overview
* **What:** Ranked candidate features by how strongly each was associated with the binary outcome, `event_730`.
* **Why:** To identify clinical and genetic features worth evaluating in later models; rankings are a screening step, not a final feature set.

## Outcome Definition (`event_730`)
* **Definition:** First recorded event on or before day 730.
* **Exclusion Criteria:** Patients censored before day 730 were excluded because their two-year outcome was unknown.

## Methodology
* **Statistical Tests:**
  * *Numeric features:* Welch’s *t*-test and Mann–Whitney *U* test
  * *Categorical features:* Chi-square and Fisher’s exact tests
* **Filter Methods:** Information gain, chi-square association, Fisher score, Pearson correlation, variance, mean absolute deviation, and mean-to-geometric-mean ratio.
* **Discretization:** Continuous values were binned into up to five quantile groups for information-gain and chi-square calculations.

## Tools & Output
* **Libraries:** Python, `pandas`, `NumPy`, `SciPy`, and `MySQLdb`
* **Output:** Exported as a CSV feature ranking

## Findings
* *Add top-ranked clinical and genetic features or key univariate screening takeaways here.*

> **Caution:** These are univariate, exploratory scores. They do not establish causation or predictive performance; perform feature selection within training folds when evaluating models.
