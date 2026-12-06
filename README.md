# Stock Market Prediction (ML)
Predict RELIANCE stock price using Historical Data + Linear Regression.

## Results (Real)
- Stock: RELIANCE.NS
- Last Close Price: 1335.70 Rs
- Predicted Tomorrow Price: 1339.08 Rs
- MAE: 14.23
- RMSE: 21.21
- R2 Score: 0.8888
- Accuracy: 98.89%

## Approach
1. Data: Downloaded 2 years RELIANCE data using yfinance
2. Feature Engineering: MA7, MA30, Daily_Return, Prev_Close, Volume
3. Model: LinearRegression (80% Train, 20% Test)
4. Backtesting: Tested on last 20% data
5. Graph shows Actual vs Predicted price are very close

## How To Run
1. Open stock_prediction.ipynb in Google Colab
2. Run all cells
3. See Graph + Tomorrow Prediction

## Technologies
Python, yfinance, pandas, matplotlib, scikit-learn
