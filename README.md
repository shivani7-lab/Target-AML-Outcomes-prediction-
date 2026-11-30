# Predicting a Two-Year First Event in Pediatric AML (TARGET-AML)

INFO-I501, Fall 2026, Group 04.

## Research question

Does a child with acute myeloid leukemia (AML) have a **first event within two years
(730 days) of diagnosis**? A first event is relapse, induction failure, death, death
without remission, or a second malignant neoplasm.

| Model | Predictors |
|---|---|
| Model 1 (baseline) | Age, sex, race, ethnicity |
| Model 2 (genetic) | Model 1 + FLT3-ITD, NPM1, CEBPA, t(8;21), inv(16) |

## Repository contents

| Path | What it is |
|---|---|
| `sql/TARGET_AML_model_table_analysis.sql` | Full data-preparation trail: explore the raw files, clean and merge them, and build the model table `aml_model_table`, with checks |
| `results/README.md` | Output of every query and check in the SQL script (summary counts only) |

## Data

All data is open-access from the NCI **Genomic Data Commons (GDC)**, project
**TARGET-AML**: <https://portal.gdc.cancer.gov/projects/TARGET-AML>.
No data files are stored in this repository. To reproduce the analysis, download:

1. The five TARGET-AML clinical spreadsheets (GDC Data Portal, TARGET-AML project,
   "Clinical Supplement" files):
   - `TARGET_AML_ClinicalData_LowDepthRNAseq_20230720`
   - `TARGET_AML_ClinicalData_Validation_20230720`
   - `TARGET_AML_ClinicalData_Discovery_20230720`
   - `TARGET_AML_ClinicalData_AML1031_20230720`
   - `TARGET_AML_ClinicalData_AAML1031_AAML0631_additionalCases`
2. The GDC clinical files `clinical.tsv` and `follow_up.tsv` (used only to validate the
   outcome).

## How to run

Requirements: MariaDB 10.11 (or MySQL 8) with phpMyAdmin or any SQL client.

1. **Import the data.** Save the first sheet of each spreadsheet as CSV and import it into
   the database with these table names: `target_aml_lowdepth`, `target_aml_validation`,
   `target_aml_discovery`, `target_aml_aaml1031`, `target_aml_additional`. Import
   `follow_up.tsv` as `follow_up` (tab-separated). Convert column names to lowercase
   snake_case on import (for example "TARGET USI" → `target_usi`, "t(8;21)" → `t_8_21`).
2. **Run the script** `sql/TARGET_AML_model_table_analysis.sql` from top to bottom
   (phpMyAdmin: select the database, open the **SQL** tab, paste, **Go**). Steps 1–7
   create views that depend on each other, so run them in order. Step 8 creates the
   table `aml_model_table`. The raw tables are never changed.
3. **Check the results.** The checks C1–C5 at the end of the script should
   match `results/README.md` (for example C1: 1,818 included, 2,114 in total).
4. **Export the modeling data.** Run the final query in the script ("USING THE TABLE")
   and export the result as CSV (1,884 rows) for the models in Python.

## Cohort

```
2,698 spreadsheet rows -> 2,144 patient IDs -> 2,114 with data -> 2,092 unique children
-> 2,021 without APL -> 1,884 under 18 (analysis data set)
-> 1,818 with a known two-year outcome (primary cohort)
```

| Analysis | Children | Outcome column | Filter |
|---|---|---|---|
| Primary | 1,818 | `event_730` | `in_model_cohort = 1` |
| Sensitivity 1 | 1,884 | `event_730_sens` | all rows (66 censored-early children counted as no event) |
| Sensitivity 2 | 1,843 | `event_730_sens` | primary cohort + children censored after at least 365 days |

Exclusions, in order: 22 TARGET-21 copies of TARGET-20 children, 71 children with acute
promyelocytic leukemia (AAML0631), 137 children aged 18 or over, and 66 children censored
event-free before day 730 (kept only for the sensitivity analyses). Every child with a
first event within 730 days is kept. In the primary cohort, 944 of 1,818 children (51.9%)
had a first event by day 730.

## Author

Shivani Goel (goelshiv@iu.edu), Neeraj Kumar Meka (mekaneerajkumar@gmail.com), Srujini Dantuluri (dantulurisrujini@gmail.com)
