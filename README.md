# WDBC Breast Cancer Benchmark

Code and results for the paper "Interpretable Machine Learning for Breast Cancer Diagnosis: A Reproducible Benchmark of Six Classifiers on the Wisconsin Diagnostic Dataset".

## How to run
1. Open Google Colab (colab.research.google.com).
2. File > Upload notebook > WDBC_Only_Notebook_v3.ipynb.
3. Runtime > Run all. No file upload or API key is needed; the WDBC dataset is loaded from scikit-learn.

Random seed: 42. Split: 70/15/15 stratified. Python 3.13, scikit-learn 1.6.1, XGBoost 3.4.1, SHAP 0.54.1.

## Contents
- WDBC_Only_Notebook_v3.ipynb: full experiment notebook
- T_*.csv: result tables (environment, hyperparameters, bootstrap CIs, repeated CV, pairwise tests, calibration)
- *.png: figures

## Data
WDBC dataset: UCI Machine Learning Repository, doi:10.24432/C5DW2B
