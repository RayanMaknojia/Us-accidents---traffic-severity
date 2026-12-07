# Predicting High-Impact Traffic Accidents (US Accidents 2016-2023)
CMPT 459 Data Mining, Fall 2026. Team: Rayan Maknojia, Yerkin Boranbayev, Riya Maknojia

Binary classification of accident severity (severity 4 = high traffic impact vs severity 1-3) on a 500k-record sample of the
[US Accidents (2016-2023)](https://www.kaggle.com/datasets/sobhanmoosavi/us-accidents/data) dataset, plus clustering,
outlier detection, feature selection and hyperparameter tuning.

## Repository structure
| Notebook | Content |
|---|---|
| `sub2 analysis/EDA_notebook.ipynb` | Deliverable 2: EDA, data quality, preprocessing (Section 7: scaling, encoding, PCA check) |
| `01_clustering.ipynb` | Cluster analysis (one algorithm per team member) and comparison |
| `02_outlier_detection.ipynb` | Outlier detection (one algorithm per team member), agreement, keep/remove decision |
| `03_feature_selection.ipynb` | Feature ranking and model with vs without feature selection |
| `04_classification_tuning.ipynb` | Classifiers (one per team member), 5-fold CV, test evaluation, hyperparameter tuning |

Every final notebook starts with the same **Section 0 (shared setup)**: data download, cleaning, preprocessing
(imputation, scaling, one-hot encoding fit on the training years only) and the time-based split
(train 2016-2021, test 2022-2023). Each notebook can therefore be run on its own, in any order.

`work/` holds each member's working copies; the four notebooks above are the merged, graded versions.

## How to run (Google Colab)
1. Open a notebook in Colab (*File > Open notebook > GitHub*, paste the repository URL, or upload the `.ipynb`).
2. *Runtime > Run all*. The first cell downloads the dataset with `kagglehub` (no Kaggle login needed for this public dataset).
   If only the full 7.7M-row file is available, a reproducible ~500k random sample is drawn from it, which takes a few minutes.
   The cleaned sample is cached as `accidents_500k_clean.pkl` for the rest of the session.
3. Slow steps (DBSCAN, Agglomerative clustering, LOF, tuning) run on fixed stratified subsamples, which are noted in each section.

Tested with Python 3, pandas, numpy, scikit-learn, matplotlib and seaborn as preinstalled in Colab.
On Kaggle, add the *US Accidents* dataset to the notebook as input; the loader finds it automatically.

## Reproducibility
`RANDOM_SEED = 42` is used for sampling, splitting, cross-validation and all models.
