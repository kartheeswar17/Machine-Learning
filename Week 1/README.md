# Week 1 – Sales Prediction using Simple Linear Regression

**Subject:** Machine Learning  
**Platform:** Jupyter Notebook

## Objective
To implement a Linear Regression model on a real-world retail dataset and predict sales from numerical input features.

## Dataset
- **Name:** Superstore Dataset – Final
- **Link:** https://www.kaggle.com/datasets/vivek468/superstore-dataset-final
- **File:** `Sample - Superstore.csv`

The dataset has 9,994 rows and 21 columns covering order details, customer segments, product categories, quantity, discount, sales and profit.

## Implementation
1. Loaded the dataset with Pandas (`encoding="latin1"`).
2. Explored it using `head()`, `shape` and `info()`.
3. Selected `Quantity` and `Discount` as input features.
4. Selected `Sales` as the target variable.
5. Split the data into 75% training and 25% testing sets using `train_test_split()` with `random_state=7`.
6. Built the model with `LinearRegression()`.
7. Trained it with `fit()`.
8. Predicted sales on the test set with `predict()`.
9. Evaluated the model using MAE and R² Score.
10. Plotted actual vs predicted sales and predicted sales for a new order.

## Results
| Metric | Value |
|---|---|
| Mean Absolute Error (MAE) | _your value_ |
| R² Score | _your value_ |

## Observations
- The R² score is low, so Quantity and Discount alone explain only a small part of the variation in sales.
- Sales also depends on product price and category, which are not included as features.
- Adding features such as Category and Sub-Category would likely improve the model.

## How to Run
```bash
pip install pandas numpy matplotlib scikit-learn jupyter
jupyter notebook Week1_Sales_Prediction.ipynb
```
Place `Sample - Superstore.csv` in the same folder as the notebook.

## Libraries Used
Pandas, NumPy, Matplotlib, Scikit-learn
