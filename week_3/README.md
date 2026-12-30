# Week 3 – Customer Segmentation using K-Means Clustering

**Subject:** Machine Learning  
**Platform:** Jupyter Notebook (Anaconda)

## Objective
To group mall customers into segments based on their annual income and spending score using K-Means clustering (unsupervised learning).

## Dataset
- **Name:** Mall Customer Segmentation Data
- **File:** `Mall_Customers.csv`

The dataset has 200 rows and 5 columns: `CustomerID`, `Gender`, `Age`, `Annual Income (k$)` and `Spending Score (1-100)`. It has no missing values and no duplicate records.

## Implementation
1. Loaded the dataset with Pandas.
2. Explored it using `head()`, `shape`, `info()` and `describe()`.
3. Checked for missing values and duplicates.
4. Plotted histograms of income and spending score.
5. Selected `Annual Income (k$)` and `Spending Score (1-100)` as features.
6. Scaled the features with `StandardScaler`.
7. Chose the number of clusters using the Elbow Method and Silhouette Score for k = 2 to 10.
8. Trained `KMeans` with k = 5 (`random_state=10`).
9. Plotted the segments and centroids.
10. Evaluated the model with the Silhouette Score and summarised each segment.

## Results
| Metric | Value |
|---|---|
| Number of clusters (k) | 5 |
| Silhouette Score | 0.5547 |

| Segment | Customers | Avg Income (k$) | Avg Spending Score | Description |
|---|---|---|---|---|
| 0 | 39 | 86.54 | 82.13 | High income, high spending |
| 1 | 81 | 55.30 | 49.52 | Average income, average spending |
| 2 | 35 | 88.20 | 17.11 | High income, low spending |
| 3 | 22 | 25.73 | 79.36 | Low income, high spending |
| 4 | 23 | 26.30 | 20.91 | Low income, low spending |

## Observations
- The Silhouette Score is highest at k = 5 (0.5547), which agrees with the bend in the elbow curve.
- Segment 0 is the most valuable group for premium offers.
- Segment 2 earns well but spends little, so it is a good target for promotions.
- Segment 1 is the largest group, with 81 customers.

## How to Run
```bash
pip install pandas numpy matplotlib scikit-learn jupyter
jupyter notebook Week3_Customer_Segmentation.ipynb
```
Place `Mall_Customers.csv` in the same folder as the notebook.

## Libraries Used
Pandas, NumPy, Matplotlib, Scikit-learn
