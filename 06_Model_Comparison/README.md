# Model Comparison

The [main modeling notebook](../Main%20Code/python/TARGET_AML_Modeling.ipynb) compares clinical and clinical + genetic feature sets for decision tree, logistic regression, and random forest. It evaluates both sets on the same 364 held-out patients and includes a majority-class benchmark.

Cutoffs are selected on repeated validation splits using mean Youden's J. The notebook reports held-out metrics and ROC curves for both feature sets and shows confusion matrices for the clinical + genetic models. See the [results table](../README.md#held-out-results).

Paired confidence intervals for performance differences, calibration, and cross-trial validation remain follow-up work.
