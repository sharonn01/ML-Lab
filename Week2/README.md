# Week 2: Customer Churn Prediction Using Logistic Regression

## Objective
Predict whether a customer will leave a telecom company (Churn) or continue using its services.

## Dataset
[Telco Customer Churn (Kaggle)](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

File: `WA_Fn-UseC_-Telco-Customer-Churn.csv` (7043 rows, 21 columns)

## Features and Target
- Features: `tenure`, `MonthlyCharges`, `TotalCharges`, `Contract`, `InternetService`
- Target: `Churn`

## Implementation
1. Loaded the dataset and displayed the first five records.
2. Converted `TotalCharges` to numeric and filled 11 blank values with 0 (new customers with tenure 0).
3. One-hot encoded `Contract` and `InternetService`.
4. Split the data into 80% training and 20% testing (stratified, `random_state=42`).
5. Scaled the features and trained a Logistic Regression model.
6. Predicted churn and evaluated the model.

## Results
| Metric | Value |
|---|---|
| Accuracy | 77.50% |
| Baseline (always predict "No") | 73.46% |
| Precision (Churn = Yes) | 0.60 |
| Recall (Churn = Yes) | 0.48 |

The model is better than the baseline, but it identifies only about half of the customers who actually churn.

## How to Run
1. Download the dataset and place it in this folder.
2. Install the libraries: `pip install pandas scikit-learn notebook`
3. Open `Week2_Customer_Churn_Prediction.ipynb` and run all cells.
