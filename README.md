# Cross-Dataset NIDS: Statistical Error Analysis and Hybrid Decision Fusion

Mini project, B.Tech Information Technology, MIT Vishwaprayag University.

## Overview
This study evaluates network intrusion detection models on UNSW-NB15 and CICIDS2017 using ten harmonized flow-level features. It includes ML/DL baselines, cross-dataset experiments, feature distribution analysis, missed-attack analysis and hybrid decision fusion.

## Files
- `project.ipynb`: Kaggle experimental notebook (rename the exported notebook to this filename before upload).

## Datasets
- [UNSW-NB15](https://research.unsw.edu.au/projects/unsw-nb15-dataset)
- [CICIDS2017](https://www.unb.ca/cic/datasets/ids-2017.html)

Dataset files are not included. The notebook uses Kaggle input paths; attach the datasets and update those paths as necessary.

## Main recorded results
The OR hybrid combines original Logistic Regression, RobustScaler Logistic Regression and Isolation Forest. On the recorded 452,460-record CICIDS subset, it achieved 96.70% attack recall and 46.79% attack F1, with 53.08% FPR. Weighted AND filtering is exploratory and requires correction of model input preprocessing, weight selection and independent validation. No live deployment is claimed.

## Environment
Python, Pandas, NumPy, scikit-learn, TensorFlow/Keras, SciPy, Matplotlib, XGBoost, LightGBM and CatBoost. The exported notebook contains historical experiments, not a fully verified end-to-end reproducible pipeline.

## Authors
Pragati Nagarkar and Nandini Chakral.
