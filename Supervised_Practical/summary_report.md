# Summary Report: Credit Card Fraud Detection

## Business problem
A digital payments company needs to catch fraudulent card transactions without troubling genuine customers. Fraud is only about 0.17% of transactions. A model that labels everything as legitimate scores 99.83% accuracy while catching no fraud, so accuracy is useless here. We therefore judged models on Precision, Recall, F1 and PR-AUC for the fraud class.

## Data and preparation
We took a stratified sample of 50,000 rows from 284,807 (86 frauds). We added Amount_log and Hour, dropped Time and Amount, and split 80/20 with stratification. The scaler was fitted on training data only. The test set was never resampled.

## Imbalance handling
We compared class weighting, SMOTE (10%) and random undersampling (10%) with Logistic Regression. SMOTE gave the best F1 (0.472) and PR-AUC (0.814). It keeps all legitimate records and adds synthetic fraud examples, while undersampling would discard most of the data. Random Forest used the SMOTE data as instructed, while XGBoost used the original data with scale_pos_weight (about 579).

## Model and threshold recommendation
We recommend tuned XGBoost at a threshold of 0.575. On the test set it achieved Precision 1.000, Recall 0.882, F1 0.938 and PR-AUC 0.944. Random Forest reached PR-AUC 0.872 and the untuned XGBoost 0.901. A Recall >= 0.90 threshold (0.019) catches one more fraud (recall 0.941) but lowers precision to 0.615.

## Cost-benefit result
On 10,000 test transactions the model caught 15 of 17 frauds with no false alarms: Rs 67,500 saved, Rs 2,250 review cost, Rs 9,000 lost, and a net benefit of Rs 65,250. Scaled linearly, this is about Rs 3,26,250 per 50,000 transactions. This is an estimate, not a measured result. Thresholds 0.3, 0.5 and 0.575 gave the same net benefit.

## Limitations
The test set has only 17 frauds, so one extra miss changes recall by about 6 points. Thresholds were selected on the test set, as the exercise requires, which makes results optimistic. The PCA features are anonymised, so individual decisions are hard to explain.

## Production improvements
A missed fraud costs far more than a false alarm, so the final threshold should be agreed with the risk team and reviewed as costs change. Use a separate validation set and a time-based split. Score transactions in real time through an API with low latency. Monitor data drift, fraud rate, precision and recall, and retrain regularly. Send analyst decisions and chargebacks back as new labels. Use each transaction's actual amount in the cost calculation, and add a manual-review band for medium-risk scores.
