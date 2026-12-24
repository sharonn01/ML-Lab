# Week 3: Customer Segmentation Using K-Means Clustering

## Objective
Group mall customers based on their annual income and spending behaviour.

## Dataset
[Mall Customer Segmentation Data (Kaggle)](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python)

File: `Mall_Customers.csv` (200 rows, 5 columns)

## Selected Features
- `Annual Income (k$)`
- `Spending Score (1-100)`

## Implementation
1. Loaded and explored the dataset (shape, information, statistics).
2. Checked for missing values and duplicates (none found).
3. Plotted histograms and box plots.
4. Scaled the features using `StandardScaler`.
5. Used the Elbow Method to choose K = 5.
6. Trained K-Means and plotted the clusters with centroids.
7. Evaluated the clustering with the Silhouette Score.

## Results
Silhouette Score: **0.5547**

## Customer Segments
| Cluster | Income | Spending | Customers | Segment | Suggested action |
|---|---|---|---|---|---|
| 0 | Medium | Medium | 81 | Average customers | Regular offers |
| 1 | High | High | 39 | Premium customers | Loyalty rewards |
| 2 | Low | High | 22 | Enthusiastic spenders | Budget-friendly deals |
| 3 | High | Low | 35 | Careful customers | Targeted promotions |
| 4 | Low | Low | 23 | Budget customers | Discounts |
