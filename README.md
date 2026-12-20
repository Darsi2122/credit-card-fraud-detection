# Credit Card Fraud Detection with Machine Learning

Group project for **LD7187 Machine Learning on Cloud**. The notebook builds, tunes and evaluates models that detect fraudulent credit card transactions in a highly imbalanced dataset.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR-USERNAME/YOUR-REPOSITORY/blob/main/ML_on_Cloud_Fraud_Detection.ipynb)

## What the notebook does

1. **Exploratory data analysis:** class imbalance, transaction amounts, fraud rate by hour and feature correlations.
2. **Pre-processing:** duplicate removal, robust scaling, hour-of-day (sine/cosine) and log-amount features, stratified 80/20 split.
3. **Imbalance handling:** comparison of no resampling, class weights, SMOTE and undersampling, with resampling kept inside the cross-validation folds.
4. **Modelling:** Logistic Regression, Random Forest and XGBoost, tuned with randomised search (optimising PR-AUC) and 5-fold stratified cross-validation.
5. **Evaluation:** precision, recall, F1-score, ROC-AUC, PR-AUC, confusion matrices, feature importance and threshold selection on a held-out test set.

## Results (held-out test set, 95 fraud cases)

| Model | Precision | Recall | F1 | ROC-AUC | PR-AUC |
|---|---|---|---|---|---|
| Logistic Regression | 0.057 | 0.874 | 0.107 | 0.967 | 0.672 |
| Random Forest | 0.921 | 0.737 | 0.819 | 0.954 | 0.802 |
| XGBoost | 0.925 | 0.779 | 0.846 | 0.983 | 0.815 |

At its selected threshold (0.7226), XGBoost reached a precision of 0.973, a recall of 0.758 and an F1-score of 0.852, detecting 72 of the 95 frauds with 2 false alarms.
Accuracy is not used to compare models, because labelling every transaction as legitimate already gives about 99.8%.

## How to run

1. Download the dataset (see below) and place `creditcard.csv` or `creditcard.xlsx` in the same folder as the notebook.
2. Install the requirements: `pip install -r requirements.txt`
3. Open `ML_on_Cloud_Fraud_Detection.ipynb` and run all cells (about 30 minutes; set `QUICK_MODE = True` in the setup cell for a faster, smaller search).

The notebook also runs in Google Colab through the badge above.

## Dataset

The data is the public *Credit Card Fraud Detection* dataset from the ULB Machine Learning Group (European card transactions, two days in September 2013, 284,807 rows, 492 frauds). It is **not included** in this repository. Download it from Kaggle and check its licence terms before reuse.

## Files

| File | Description |
|---|---|
| `ML_on_Cloud_Fraud_Detection.ipynb` | Full notebook with saved outputs |
| `requirements.txt` | Python libraries used |
| `.gitignore` | Keeps data files and cache out of the repository |

## Authors

Add your names here.
