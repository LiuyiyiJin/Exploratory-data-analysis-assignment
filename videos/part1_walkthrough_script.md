# Part 1 YouTube walkthrough recording script

Record two separate unlisted/public videos and paste their URLs into the root `README.md`.

## Video 1 — Titanic tabular workflow

1. Introduce the repository and the Titanic research question.
2. Open `part1/titanic_eda_modeling.ipynb` and show the data URL.
3. Run the quality audit: shape, types, duplicates, missingness and target balance.
4. Explain the sex/class/age visualizations and the manual insights.
5. Walk through duplicate removal, domain checks, IQR fare trimming, imputation and engineered family features.
6. Run K-means clustering and Isolation Forest; explain why anomaly counts are reported.
7. Run the preprocessing pipeline and compare Logistic Regression, Random Forest and HistGradientBoosting.
8. Explain cross-validation, permutation importance and the selected model.
9. Show the guarded AutoVIML cell and explain how to enable it in Colab.

## Video 2 — Time-series workflow

1. Introduce the Melbourne daily minimum temperature forecasting question.
2. Open `part1/daily_temperature_timeseries.ipynb` and run the chronological EDA.
3. Explain missing calendar dates, rolling trend and seasonal plots.
4. Walk through calendar reindexing, interpolation, robust anomaly treatment and lag/rolling features.
5. Run K-means regimes and Isolation Forest multivariate anomaly detection.
6. Explain why the first 80% of time is training and the final 20% is the test period.
7. Compare Linear Regression, Random Forest and HistGradientBoosting using MAE, RMSE and R².
8. Show the actual-versus-predicted chart and explain the AutoVIML extension.
9. Close with the main findings and repository user journey.
