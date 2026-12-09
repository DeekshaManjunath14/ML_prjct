# Monthly Sales Forecasting

Forecasts monthly sales from historical order data with a Linear Regression model.

## How it works
1. Reads `train.csv` and parses `Order Date` (day-first format).
2. Aggregates `Sales` by month.
3. Builds features: month, year, and the previous month's sales (`lag_1`).
4. Splits the data chronologically (first 80% for training, last 20% for testing), so no future data leaks into training.
5. Trains a Linear Regression model and reports MAE and RMSE on the test period.
6. Forecasts the next 6 months and plots historical, predicted and forecast values.

## Dataset
CSV file named `train.csv` with at least the columns `Order Date` and `Sales`.

## Tech stack
- Python
- pandas, NumPy, scikit-learn, Matplotlib

## Getting started
1. Clone the repository and open its folder.
2. Install dependencies:
   pip install -r requirements.txt
3. Place `train.csv` in the project folder.
4. Run the script:
   python <script-name>.py

## Limitations
- The 6-month forecast keeps `lag_1` fixed at the last observed month instead of feeding each prediction forward, so later months in the forecast are less reliable.
- Linear Regression with three features does not capture seasonality in detail.

## Future improvements
- Recursive multi-step forecasting
- Seasonal features or models (SARIMA, Prophet)
- Compare against a naive baseline
