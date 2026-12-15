# Sales Prediction with Linear Regression

Predicts product sales from advertising spend on TV, radio and newspaper.

## Dataset
200 records with three features (TV, Radio, Newspaper ad spend) and one target (Sales).

## Approach
1. Explored the data with Pandas (`info`, `describe`).
2. Split the data into training (80%) and test (20%) sets.
3. Standardized the features with `StandardScaler`.
4. Trained a `LinearRegression` model and plotted predicted vs. actual sales.

## Result
**R² = 0.885** on the test set: the model explains about 89% of the variation in sales.

## Tools
Python · Pandas · NumPy · Scikit-learn · Matplotlib · Jupyter / Google Colab
