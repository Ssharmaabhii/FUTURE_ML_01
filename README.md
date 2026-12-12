# FUTURE_ML_01 — Sales & Demand Forecasting

## Business problem
Forecast daily store demand from historical sales so a store manager can plan inventory and staffing.

## Workflow
1. Generate reproducible illustrative daily sales data (replace with real/anonymized data when available).
2. Parse dates, sort chronologically, check missing values and aggregate to daily demand.
3. Engineer calendar, trend, lag and rolling-mean features.
4. Compare a seasonal-naive baseline with a Random Forest regressor.
5. Use a chronological holdout split; report MAE, RMSE and WAPE.
6. Refit on all observations and recursively forecast the next 30 days.
7. Visualize historical sales, holdout performance and future forecast.

## Run
```bash
pip install -r requirements.txt
streamlit run app.py
```

## Input data format
CSV with columns `date` and `sales` (one row per transaction/day; multiple rows per date are aggregated). If using a real dataset, ensure `date` parses correctly and `sales` is numeric and non-negative.

## Evaluation note
Synthetic data is provided for a reproducible demo. Metrics from synthetic data are not evidence of real-world business performance. For a real deployment, validate with a rolling-origin backtest and account for promotions, holidays, stockouts and price changes.
