# TARGET-AML Modeling Notebook

Open [TARGET_AML_Modeling.ipynb](TARGET_AML_Modeling.ipynb) in Jupyter and run the cells in order. The notebook imports NumPy, pandas, Matplotlib, SciPy, scikit-learn, and `MySQLdb` (provided by `mysqlclient`). Build [aml_model_table](../../02_Data_Preparation/README.md) first. Set the MySQL host and database in the connection cell for your environment and enter your credentials when prompted.

The notebook verifies the SQL outcome, then uses a stratified 80/20 split of the 1,817 children with known outcomes. It trains on 1,453 patients and evaluates on 364 held-out patients. Within the training set, 10 repeated stratified splits are shared by both feature sets. Each repeat learns continuous-variable imputation and scaling from the fitting subset. Candidate cutoffs (0.35, 0.50, and 0.65) are compared using mean validation Youden's J.

The notebook refits preprocessing and classifiers on the full training set and evaluates the selected cutoffs against the majority-class benchmark. See the [root README](../../README.md#held-out-results) for the saved results and the notebook for the full metrics, ROC panels, and confusion matrices.
