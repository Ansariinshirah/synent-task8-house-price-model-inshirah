# Model Evaluation

Two regression models were trained on the house price dataset and evaluated on a held-out test set (20% of the data).

| Model | RMSE (Lakh Rs) | R2 Score |
|---|---|---|
| Linear Regression | 82.83 | 0.655 |
| Random Forest | 65.05 | 0.787 |

**Best model:** Random Forest Regressor

- **RMSE:** average prediction error, in lakh rupees (lower is better).
- **R2 score:** share of price variation explained by the model (higher is better).

## Conclusion

Random Forest performed better than Linear Regression. It reduced the error by about 18 lakh rupees (RMSE 65.05 vs 82.83) and explained about 79% of the variation in house prices (R2 0.787 vs 0.655). House prices depend on location and area in a non-linear way, which a tree-based model captures better than a straight-line model.