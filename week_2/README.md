# Week 2 – Customer Churn Prediction using Logistic Regression

**Subject:** Machine Learning  
**Platform:** Jupyter Notebook (Anaconda)

## Objective
To implement Logistic Regression on a telecom dataset and predict whether a customer will leave the company (Churn) or stay.

## Dataset
- **Name:** Telco Customer Churn
- **Link:** https://www.kaggle.com/datasets/blastchar/telco-customer-churn
- **File:** `WA_Fn-UseC_-Telco-Customer-Churn.csv`

The dataset has 7,043 rows and 21 columns covering customer demographics, services, contract type, charges and churn status.

## Implementation
1. Loaded the dataset with Pandas.
2. Displayed the first five records using `head()`.
3. Selected `tenure`, `MonthlyCharges`, `TotalCharges`, `Contract` and `InternetService` as input features.
4. Selected `Churn` as the target variable.
5. Handled missing values: converted `TotalCharges` to numeric and filled blanks with the median.
6. Converted categorical data into numbers: `Churn` (Yes = 1, No = 0) and one-hot encoding for `Contract` and `InternetService`.
7. Split the data into 80% training and 20% testing sets using `train_test_split()` with `random_state=42`.
8. Trained the model with `LogisticRegression()`.
9. Predicted churn (Yes) or stay (No) on the test set with `predict()`.
10. Calculated the model accuracy with `accuracy_score()`.

## Results
| Metric | Value |
|---|---|
| Accuracy | _your value_ |

## Observations
- Customers with short tenure and month-to-month contracts are more likely to churn.
- Accuracy alone can mislead because the dataset has more "No" than "Yes" churn cases.
- Adding more features and checking precision and recall would improve the evaluation.

## How to Run
```bash
pip install pandas numpy scikit-learn jupyter
jupyter notebook Week2_Customer_Churn_Prediction.ipynb
```
Place `WA_Fn-UseC_-Telco-Customer-Churn.csv` in the same folder as the notebook.

## Libraries Used
Pandas, NumPy, Scikit-learn
