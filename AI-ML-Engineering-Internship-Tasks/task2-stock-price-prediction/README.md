# Task 2: Predict Future Stock Prices (Short-Term)

## Objective
Predict the next trading day's closing price for a stock using historical OHLCV data.

## Dataset
Apple (AAPL) daily price history, 2021–2026, fetched live via the `yfinance` library.

## Approach
- **Target:** next day's `Close` price (`Close` shifted back one row)
- **Features:** `Open`, `High`, `Low`, `Close`, `Volume`
- **Train/test split:** chronological (80/20), **not** randomly shuffled — shuffling time-series data causes data leakage (training on "future" rows to predict "past" rows), which the notebook explicitly avoids
- **Models:** Linear Regression, Random Forest Regressor (100 trees)
- **Evaluation:** MAE, RMSE, MSE, R²
- Visualizations: full price history with train/test boundary, actual-vs-predicted for each model, Random Forest feature importance

## Key Findings
- Both models achieve high R² because consecutive trading days are highly autocorrelated — `Close` is by far the strongest predictor of next-day `Close`.
- This is next-day lag prediction, not genuine multi-day forecasting, and ignores external factors (news, earnings, macro events).
- A correct chronological split was essential — a random split would have produced misleadingly high accuracy via lookahead bias.

## Tools
`pandas`, `numpy`, `yfinance`, `scikit-learn`, `matplotlib`, `seaborn`
