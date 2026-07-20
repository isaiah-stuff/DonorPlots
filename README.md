# Donor Database Analysis & Engagement Prediction

Exploratory analysis and predictive modeling on a nonprofit donor database, aimed at understanding giving patterns and forecasting donor **Engagement Level** over time.

## Overview

This notebook works with a donor database (`CIC_Donor_Database.xlsx`) to:

1. **Clean and prepare the data** — strips currency formatting (`$`, `,`) from transaction fields and coerces them to numeric, converts transaction dates, and maps `Engagement Level` (Cold → On Fire!) to an ordinal scale.
2. **Explore the data** — correlation heatmap, skew/histograms, and a pairplot of numeric features colored by engagement level to surface relationships between giving behavior and engagement.
3. **Engineer features** — derives days between first/second gift, days to largest gift, and a `yearMth` period used for time-based splitting.
4. **Model engagement level** — trains and compares multiple estimators (XGBoost, HistGradientBoosting Regressor/Classifier, LightGBM) using a rolling **time-series cross-validation** scheme (train on all prior months, test on the next), both with and without `RobustScaler` feature scaling.
5. **Evaluate over time** — aggregates R², MAE, RMSE, and MSE per model per month, then plots each metric's trend over time to see how model performance drifts.

## Data

- **Input file:** `CIC_Donor_Database.xlsx` (not included — place in the same directory as the notebook)
- **Key columns used:**
  - `First Transaction Amount`, `Second Transaction Amount`, `Largest Transaction Amount`, `Lifetime Giving`
  - `First Transaction Date`, `Second Transaction Date`, `Largest Transaction Date`
  - `Engagement Level` (target: Cold, Cool, Warm, Hot, On Fire!)

## Requirements

```
numpy
pandas
matplotlib
seaborn
scikit-learn
xgboost
lightgbm
openpyxl
```

Install with:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn xgboost lightgbm openpyxl
```

## Usage

1. Place `CIC_Donor_Database.xlsx` in the project directory.
2. Open `DonorDatabasePlots.ipynb` in Jupyter.
3. Run all cells top to bottom.

## Outputs

- Correlation heatmap and distribution histograms of numeric giving fields
- Pairplot of numeric features by engagement level
- Per-model performance tables (scaled vs. unscaled)
- Time series plots of R², MAE, RMSE, and MSE for each model

## Notes

- Numeric giving fields are log-transformed (`log1p`) before EDA to reduce skew.
- Time-series CV expands the training window month by month, so early months may have very little training data.
- Some models in the estimator dictionary (Linear Regression, Random Forest) are commented out and can be re-enabled for comparison.

## License

Add a license of your choice (e.g., MIT) if this project will be shared publicly.
