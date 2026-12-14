# Task 8: House Price Prediction (Machine Learning)

**Author:** Inshirah Ansari
**Internship:** Synent Technologies, Data Science Internship Program

## Problem Statement

Predict the price of a house from its features (such as area, number of bedrooms and bathrooms) by building and comparing machine learning regression models.


## Key Insights

- Random Forest outperformed Linear Regression: RMSE of about 65 lakh vs 83 lakh, and R2 of 0.787 vs 0.655.
- House prices depend on location and area in a non-linear way, which tree-based models capture better than linear regression.
- Cleaning the target was essential: prices were stored as text ("42 Lac", "1.40 Cr") and had to be converted to numbers.
- The price-per-square-foot column was excluded to avoid data leakage.

## Dataset

- **Name:** House Price Dataset
- **Source:** Kaggle
- **Target variable:** `price`
- **File:** `data/Housing.csv`

## Approach

1. **Data preprocessing:** removed duplicates and missing values, and converted text columns (such as yes/no features) into numeric columns using one-hot encoding.
2. **Feature selection:** computed the correlation of each feature with `price` and kept features with an absolute correlation above 0.2.
3. **Train/test split:** 80% training and 20% testing (`random_state=42`).
4. **Model training:** trained two models:
   - Linear Regression
   - Random Forest Regressor (200 trees)
5. **Evaluation:** compared the models using RMSE and R² score on the test set.


## Results

| Model | RMSE (Lakh Rs) | R2 Score |
|---|---|---|
| Linear Regression | 82.83 | 0.655 |
| Random Forest | 65.05 | 0.787 |

**Conclusion:** Random Forest performed better, with a lower RMSE (65.05 vs 82.83 lakh) and a higher R2 score (0.787 vs 0.655). Prices depend on location and area in a non-linear way, which tree-based models capture better than linear regression.

Full metrics are in `outputs/metrics.md`.


## Screenshots

- feature selection (correlation)
- train/test split
- train and evaluate both model
- heatmap

## How to Run

1. Clone the repository and open its folder.
2. Install the requirements:
   ```
   pip install -r requirements.txt
   ```
3. Open the notebook and run all cells:
   ```
   jupyter notebook notebooks/08_model.ipynb
   ```
   (The notebook was built in Google Colab. If you run it locally, change the file path to `../data/Housing.csv`.)

## Tools Used

Python, Pandas, NumPy, Seaborn, Matplotlib, Scikit-learn, Google Colab
