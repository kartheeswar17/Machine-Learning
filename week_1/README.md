# Week 1 – Sales Prediction using Simple Linear Regression

**Subject:** Machine Learning  
**Platform:** Jupyter Notebook (Anaconda)

## Objective
To implement a Simple Linear Regression model on a real-world retail dataset and predict sales from a single numerical input feature.

## Dataset
- **Name:** Superstore Dataset – Final
- **Link:** https://www.kaggle.com/datasets/vivek468/superstore-dataset-final
- **File:** `Sample - Superstore.csv`

The dataset has 9,994 rows and 21 columns covering order details, customer segments, product categories, quantity, discount, sales and profit.

## Implementation
1. Loaded the dataset with Pandas (`encoding="latin1"`).
2. Explored it using `head()`, `shape` and `info()`.
3. Selected `Quantity` as the independent variable (input feature).
4. Selected `Sales` as the dependent variable (target).
5. Split the data into 75% training (7,495 rows) and 25% testing (2,499 rows) sets using `train_test_split()` with `random_state=7`.
6. Built the model with `LinearRegression()`.
7. Trained it with `fit()`.
8. Predicted sales on the test set with `predict()`.
9. Evaluated the model using MAE and R² Score.
10. Plotted actual vs predicted sales and predicted sales for a new order (Quantity = 8 → 484.13).

## Results
| Metric | Value |
|---|---|
| Intercept | 16.64 |
| Coefficient (Quantity) | 58.44 |
| Mean Absolute Error (MAE) | 239.47 |
| R² Score | 0.0544 |

Fitted line: **Sales = 16.64 + 58.44 × Quantity**

## Observations
- The R² score is low (about 5%), so Quantity alone explains only a small part of the variation in sales.
- Sales also depends on product price and category, which are not included as features.
- Adding features such as Discount, Category and Sub-Category would likely improve the model.

## How to Run
```bash
pip install pandas numpy matplotlib scikit-learn jupyter
jupyter notebook week_1.ipynb
```
Place `Sample - Superstore.csv` in the same folder as the notebook.

## Libraries Used
Pandas, NumPy, Matplotlib, Scikit-learn
