# Week 1: Sales Prediction Using Simple Linear Regression

## Objective
Build a basic Linear Regression model on a retail dataset to predict sales from numerical input features.

## Dataset
[Superstore Dataset – Final (Kaggle)](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)

File: `Sample - Superstore.csv` (9994 rows, 21 columns)

The dataset contains retail transaction details, including orders, customer segments, product categories, quantity, discount, sales and profit.

## Features and Target
- Input features: `Quantity`, `Discount`
- Target variable: `Sales`

## Implementation
1. Loaded the dataset using Pandas.
2. Explored the first five rows, shape and data types.
3. Selected `Quantity` and `Discount` as inputs and `Sales` as the target.
4. Split the data into 80% training (7995 rows) and 20% testing (1999 rows) with `random_state=42`.
5. Trained a `LinearRegression` model.
6. Predicted sales for the test data.
7. Evaluated the model using MAE and R2 Score.

## Results
| Item | Value |
|---|---|
| Intercept | 46.95 |
| Coefficient of Quantity | 52.74 |
| Coefficient of Discount | -128.73 |
| Mean Absolute Error (MAE) | 274.98 |
| R2 Score | 0.0363 |

## Conclusion
Predicted sales rise with quantity and fall with discount. However, the R2 score shows that these two features explain only about 3.6% of the variation in sales. Adding features such as product category or sub-category may improve the model.

## Tools Used
Python, Pandas, Scikit-learn, Google Colab

## How to Run
1. Download the dataset from the link above.
2. Upload the notebook to Jupyter or Google Colab.
3. Update the file path in `pd.read_csv()` to match the location of the CSV.
4. Run all cells. Outside Colab, remove the Google Drive mount cell.
