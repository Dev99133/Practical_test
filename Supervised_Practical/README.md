
# Credit Card Fraud Detection (Supervised Learning)

Imbalanced classification with threshold optimisation, using Logistic Regression, Random Forest and XGBoost.

**Dataset:** https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud (not included in this repo; download `creditcard.csv`)

**Final model:** tuned XGBoost. **Optimal threshold: 0.5749** (also stored as `pipeline.optimal_threshold_`).

| Metric (test set) | Value |
|---|---|
| Precision | 1.000 |
| Recall | 0.882 |
| F1 | 0.938 |
| PR-AUC | 0.944 |

## How to run
```
pip install -r requirements.txt
jupyter notebook FraudDetection_SupervisedLearning.ipynb
```
Keep `creditcard.csv` in the same folder and choose *Run All*.

## Using the saved model
The pipeline expects columns V1-V28, `Amount_log = log1p(Amount)` and `Hour = (Time % 86400) // 3600`.

## Screenshots
![PR curves](screenshots/09_all_pr.png)
![Feature importance](screenshots/06_importance.png)

## Video
Add your video link here.
