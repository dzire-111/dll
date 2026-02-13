Author: Desire Sharma

# 📈 Stock Price Forecast App

An interactive Streamlit web application that forecasts stock prices using historical data from Yahoo Finance and a Linear Regression model.

---

## 🚀 Features

- Real-time stock data retrieval using `yfinance`
- Custom ticker input (e.g., AAPL, TSLA, MSFT)
- Adjustable analysis period (30–365 days)
- Linear Regression model for price prediction
- Model performance metrics:
  - RMSE (Root Mean Squared Error)
  - R² Score
- Interactive price prediction chart
- Next-day stock price forecast
- Clean, user-friendly dashboard interface

---

## 🛠 Technologies Used

- Python
- Streamlit
- yfinance
- Pandas & NumPy
- Scikit-learn
- Matplotlib

---

## ⚙️ How It Works

1. User selects a stock ticker and time range
2. Historical stock data is downloaded from Yahoo Finance
3. Dates are converted into numerical format
4. Linear Regression model is trained
5. Predictions are generated
6. Model accuracy is evaluated using RMSE & R²
7. Next-day forecast is calculated

---

## 📊 Model Type

Linear Regression (Supervised Machine Learning)

Note: This is a basic predictive model for educational and demonstration purposes and should not be used for real financial decisions.

---

## ▶️ How to Run

```bash
pip install -r requirements.txt
streamlit run streamlit_app.py
