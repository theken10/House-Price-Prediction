# House Price Model Evaluation Checklist

This project uses Linear Regression for house-price prediction. Use this
checklist when reviewing a training run or extending the notebook.

## Data checks
- [ ] Record the dataset source, row count, feature columns, and target column.
- [ ] Inspect missing values, duplicate rows, and invalid numeric values.
- [ ] Check target distribution and unusually high or low prices.
- [ ] Split training and test data before fitting preprocessing steps.
- [ ] Fit imputers, encoders, and scalers on training data only.

## Regression metrics
Report more than one metric so model errors are interpretable:

- **MAE**: average absolute prediction error, in the target's currency units.
- **RMSE**: penalizes large errors more strongly than MAE.
- **R²**: proportion of target variance explained by the model; it can be
  negative when the model performs worse than predicting the test mean.

Always state the test-set size and avoid comparing scores from different
splits as if they were directly equivalent.

## Validation and diagnostics
- [ ] Compare against a simple baseline (predict the training-set median).
- [ ] Plot actual versus predicted prices.
- [ ] Inspect residuals for patterns and changing variance.
- [ ] Check whether errors differ across important property segments.
- [ ] Keep the test set untouched until model selection is complete.
- [ ] Record the random seed and exact feature set for reproducibility.

## Reporting
Include the split strategy, preprocessing steps, metrics, limitations, and
known data-quality issues with every reported result. Do not claim that a
model is suitable for real property valuation without external validation
on representative, recent market data.
