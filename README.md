# Beta-Bank Customer Churn Prediction

## Business Problem
Beta-Bank wanted to reduce customer churn by identifying clients at risk of leaving. This project aimed to build a predictive model to help the bank proactively retain high-risk customers, improving both revenue and customer satisfaction.

## Project Summary
The purpose of this project is to identify factors contributing to customer churn at Beta Bank and provide insights to prevent it. The analysis includes exploring and visualizing key features, followed by building predictive models using Logistic Regression and Random Forest. Model performance is evaluated using F1 score and ROC AUC to determine the most effective approach for predicting customer churn.

## Dataset
The dataset used is proprietary to TripleTen and is not included. The notebook demonstrates workflow, feature engineering, and modeling techniques; similar datasets can be substituted to replicate results.

## Tools & Technologies
- Python 3
- Pandas, NumPy
- Matplotlib
- Scikit-learn:
  - LogisticRegression
  - RandomForestClassifier
  - train_test_split
  - Metrics: accuracy_score, precision_score, recall_score, f1_score, roc_auc_score, classification_report, confusion_matrix

## Approach / Methodology
1. Data cleaning and preprocessing
2. Exploratory Data Analysis (EDA)
3. Feature engineering
4. Handling class imbalance
5. Model building: Logistic Regression and Random Forest
6. Model evaluation: F1 score, ROC AUC

## Key Results / Insights
- Random Forest achieved an F1 score of 60% and a ROC AUC of 0.86.
- The difference between ROC AUC and F1 score indicates some class imbalance.
- Approximately 20% of Beta Bank customers have left, while 80% have stayed, highlighting churn patterns in the data.
- Further tuning and imbalance-handling techniques could improve model reliability.


## Conclusion
In conclusion, the Random Forest model achieved an F1 score of 60% using current parameters. Additional hyperparameter tuning and techniques to address class imbalance may improve performance and create a more reliable model.

