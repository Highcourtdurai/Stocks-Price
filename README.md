# 📈 Stock Price Analysis & Prediction

> **A financial time series analysis and prediction project** that analyses historical stock price data, computes technical indicators, identifies price trends and volatility patterns, and forecasts future stock prices using machine learning and statistical models.

---

## 📌 Project Overview

Stock price prediction is one of the most challenging and widely studied problems in data science — prices are influenced by countless external factors, yet historical patterns still carry predictive signal. This project focuses on:

1. **Analysing** historical stock price behaviour — trends, volatility, returns, and correlations
2. **Engineering** financial technical indicators from raw OHLCV data
3. **Forecasting** future prices or price direction using time series and ML models

This is a **quantitative finance meets data science** project that demonstrates the ability to work with financial data, a domain frequently encountered in fintech, banking, trading, and investment analytics roles.

---

## 🎯 Problem Statement

> *Given historical stock price data (Open, High, Low, Close, Volume), analyse price behaviour and build a model to forecast future closing prices or predict price direction.*

**Why this matters:**
- **Traders** use price forecasts to make buy/sell decisions
- **Risk managers** use volatility analysis to size positions and set stop-losses
- **Analysts** use trend indicators to generate market insights and reports
- **Quant teams** use ML models as one signal in algorithmic trading strategies

---

## 🗂️ Project Structure

```
Stocks-Price/
│
├── stocks.csv        # Historical stock price data (OHLCV format)
└── Stocks.ipynb      # Full analysis, feature engineering & prediction notebook
```

---

## 🔬 Technical Deep Dive

### 1. Data Loading & Inspection

- Loaded `stocks.csv` containing historical daily stock data: **Open, High, Low, Close, Volume** (OHLCV format).
- Parsed date columns as a proper `DatetimeIndex` for time series operations.
- Inspected for missing trading days, gaps, and anomalies (e.g., stock splits, dividend adjustments).
- Set the date as the index to enable time-based slicing and resampling.

### 2. Exploratory Data Analysis (EDA)

- Plotted **closing price over time** — identifying long-term trend, bull/bear phases, and major volatility events.
- Computed and visualised **daily returns** (`(Close_t - Close_t-1) / Close_t-1`) — the foundational metric for all financial performance analysis.
- Analysed **trading volume** alongside price — volume spikes often precede or confirm significant price moves.
- Computed **rolling statistics** (30-day and 90-day moving averages) to smooth noise and reveal underlying trend direction.
- Plotted **return distribution** — checking for fat tails and skewness, which are characteristic of financial return series.

### 3. Technical Indicator Engineering

Derived the following standard financial indicators as model features:

| Indicator | Description |
|---|---|
| **SMA (Simple Moving Average)** | Average closing price over N days — trend direction signal |
| **EMA (Exponential Moving Average)** | Weighted moving average, more sensitive to recent prices |
| **RSI (Relative Strength Index)** | Momentum oscillator — identifies overbought (>70) / oversold (<30) conditions |
| **MACD (Moving Average Convergence Divergence)** | Trend-following momentum indicator — signal line crossovers indicate buy/sell |
| **Bollinger Bands** | Price envelope based on ±2 std dev from SMA — identifies volatility expansion |
| **Daily Returns** | Percentage change in closing price — direct measure of day-to-day performance |
| **Rolling Volatility** | Standard deviation of returns over a rolling window — risk measure |

### 4. Volatility & Risk Analysis

- Computed **annualised volatility** from daily returns — the standard risk metric used in finance.
- Calculated **Sharpe-style return-to-risk ratio** to evaluate historical performance quality.
- Identified periods of **high volatility clustering** — a characteristic of financial markets (volatility begets volatility), modelled in professional settings with GARCH.

### 5. Price Prediction Model

Built and evaluated forecasting models on the prepared feature set:

- **LSTM (Long Short-Term Memory)** — deep learning model that captures long-range temporal dependencies in sequential price data; well-suited for financial time series
- **Linear Regression / Ridge Regression** — baseline models using lagged features and technical indicators as inputs
- **ARIMA / SARIMA** — classical statistical forecasting applied to the closing price series

**Target variable options explored:**
- Predicting the **next day's closing price** (regression)
- Predicting **price direction** — Up / Down (binary classification)

**Evaluation metrics:**
- Regression: **MAE**, **RMSE**, **MAPE**
- Classification: **Accuracy**, **Precision**, **Recall**, **F1 Score**

---

## 📊 Key Insights from Analysis

| Observation | Insight |
|---|---|
| Price follows a long-term uptrend with periodic corrections | Trend-following strategies have historical validity |
| Return distribution has fat tails vs. normal distribution | Standard risk models underestimate extreme events |
| Volume spikes correlate with sharp price movements | Volume is a leading confirmation signal |
| RSI correctly flagged overbought zones before pullbacks | Technical indicators add interpretable predictive signal |
| Volatility clustering is clearly visible | Risk is not constant — position sizing should adapt dynamically |

---

## 🛠️ Tech Stack

| Category | Tools |
|---|---|
| Language | Python 3 |
| Data Manipulation | Pandas, NumPy |
| Visualisation | Matplotlib, Seaborn |
| Technical Indicators | Pandas (manual) / TA-Lib |
| ML / Deep Learning | Scikit-learn, TensorFlow / Keras (LSTM) |
| Statistical Forecasting | Statsmodels (ARIMA) |
| Environment | Jupyter Notebook |

---

## 🚀 How to Run Locally

```bash
# 1. Clone the repository
git clone https://github.com/Charu305/Stocks-Price.git
cd Stocks-Price

# 2. Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn statsmodels tensorflow jupyter

# 3. Launch the notebook
jupyter notebook Stocks.ipynb
```

---

## 📁 Dataset Overview

**`stocks.csv`** — Historical daily stock price data in OHLCV format:

| Column | Description |
|---|---|
| `Date` | Trading date |
| `Open` | Opening price of the session |
| `High` | Highest price of the session |
| `Low` | Lowest price of the session |
| `Close` | Closing price of the session (primary target) |
| `Volume` | Number of shares traded that day |

---

## 💡 Key Learnings & Takeaways

- **Financial data requires domain-aware preprocessing** — stock prices are non-stationary by nature (they trend). Working with **returns** (percentage changes) rather than raw prices is standard practice because returns are closer to stationary and comparable across stocks.
- **Technical indicators are engineered features** — RSI, MACD, and Bollinger Bands are not magic; they are mathematical transformations of price and volume data. Understanding their formulas means you can explain them clearly in any interview.
- **Predicting direction is often more useful than predicting exact price** — saying "the price will be ₹245.72 tomorrow" is less actionable than "the price is likely to go up tomorrow." Classification framing can be more practically valuable than regression.
- **LSTM is not automatically better** — on shorter datasets or shorter forecast horizons, a well-tuned ARIMA or even a Ridge Regression with lagged features can outperform LSTM while being far more interpretable.
- **Backtesting matters** — evaluating on a hold-out test period that respects the time ordering of data is critical. Randomly splitting financial time series causes data leakage and inflated metrics.

---

## ⚠️ Disclaimer

This project is for **educational and research purposes only**. Stock price predictions from any model are not financial advice and should not be used for actual trading or investment decisions.

---

## 👩‍💻 Author

**Charunya**
🔗 [GitHub Profile](https://github.com/Charu305)

---

## 📄 License

This project is developed for educational and analytical purposes.
