# Predicting a Two-Year First Event in Pediatric AML (TARGET-AML)

INFO-I501, Fall 2026, Group 04.

## Research question

Do diagnostic genetic markers improve prediction of a **first event within 730 days of diagnosis** in children with acute myeloid leukemia (AML)? A first event includes relapse, induction failure, death, death without remission, or a second malignant neoplasm.

The [main modeling notebook](Main%20Code/python/TARGET_AML_Modeling.ipynb) is the reference for the cohort, model implementation, and results.

## Data and cohort

The study uses clinical supplement data from the [NCI Genomic Data Commons TARGET-AML project](https://portal.gdc.cancer.gov/projects/TARGET-AML). The cohort includes children under 18 from trials AAML03P1, AAML0531, AAML1031, and CCG2961, after removing duplicate patient records and excluding acute promyelocytic leukemia (APL), including FAB M3 cases.

| Two-year outcome | Children |
| --- | ---: |
| First event by day 730 | 944 |
| Known to be event-free through day 730 | 873 |
| Censored before day 730 with no observed event | 65 |
| **Total eligible** | **1,882** |

The notebook checks that its outcome labels match the SQL column `event_730`. The 65 early-censored children are included in descriptive summaries. Their two-year status is unknown, so the binary models use the **1,817** children with known outcomes.

## Modeling and evaluation

| Feature set | Predictors |
| --- | --- |
| Clinical | Age at diagnosis, recorded sex, white blood cell count, bone marrow blast percentage, and peripheral blood blast percentage |
| Clinical + Genetics | The same clinical predictors plus FLT3-ITD, NPM1, CEBPA, t(8;21), and inv(16), with a separate missing indicator for each marker |

The notebook compares decision tree, logistic regression, and random forest classifiers against a majority-class benchmark. It uses a stratified 80/20 split with **1,453 training** and **364 held-out test** patients.

1. Within the training set, run 10 repeated stratified 80/20 fitting and validation splits. Both feature sets use the same patient splits.
2. In each repeat, learn continuous-variable imputation medians and scaling parameters from the fitting subset and apply them to validation data.
3. For each feature set and classifier, choose among cutoffs of 0.35, 0.50, and 0.65 based on mean validation Youden's J (sensitivity + specificity minus 1).
4. Refit preprocessing and models on the full training set and evaluate on the held-out test set using the selected cutoffs.

## Held-out results

The table summarizes the saved run in the main notebook. All six models selected a cutoff of 0.50.

| Classifier | Clinical AUROC | Clinical + Genetics AUROC | Clinical balanced accuracy | Clinical + Genetics balanced accuracy |
| --- | ---: | ---: | ---: | ---: |
| Decision tree | 0.535 | 0.546 | 0.535 | 0.546 |
| Logistic regression | 0.565 | **0.654** | 0.539 | **0.623** |
| Random forest | 0.571 | 0.631 | 0.539 | 0.589 |

The majority-class benchmark scored 0.500 on both metrics. Logistic regression had the largest observed AUROC gain from adding genetics (+0.089). The [modeling notebook](Main%20Code/python/TARGET_AML_Modeling.ipynb) contains the full test metrics, validation summaries, ROC panels, and confusion matrices.

## Repository and run instructions

1. **Acquire and import the data.** Follow the [data acquisition guide](01_Data_Acquisition/README.md) for the five TARGET-AML clinical supplements, the GDC validation files, and the database import conventions.
2. **Prepare the modeling table.** In MySQL or MariaDB, run the [data preparation SQL](02_Data_Preparation/sql/TARGET_AML_model_table_analysis.sql) in order to build `aml_model_table`. Compare cohort counts with the [saved SQL checks](02_Data_Preparation/outputs/sql_output.md).
3. **Run the main notebook.** Use a Jupyter environment with NumPy, pandas, Matplotlib, SciPy, scikit-learn, and `mysqlclient` (imported as `MySQLdb`). Open the [modeling notebook](Main%20Code/python/TARGET_AML_Modeling.ipynb) and run the cells in order. The notebook reads from `aml_model_table` and prompts for credentials. Set the host and database for your environment in the connection cell. See the [notebook run guide](Main%20Code/python/readme.md).
4. **Explore the descriptive results.** See the [descriptive analysis notebook](03_Descriptive_Analysis/Python/TARGET_AML_descriptive_analysis.ipynb) and its [saved findings](03_Descriptive_Analysis/Findings/README.md).

5. **Review the results.** See the [model comparison](06_Model_Comparison/) and [findings and presentation summary](Findings%20%26%20Presentation/README.md).

## Authors

Shivani Goel (goelshiv@iu.edu), Neeraj Kumar Meka (mekaneerajkumar@gmail.com), Srujini Dantuluri (dantulurisrujini@gmail.com)
