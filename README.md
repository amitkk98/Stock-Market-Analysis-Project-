# 📈 Stock Market Analysis Project  

## 🎯 Project Goal  
The goal of this project is to **analyze and compare the performance** of four major companies in the stock market:  
- Apple (AAPL)  
- Microsoft (MSFT)  
- Netflix (NFLX)  
- Google (GOOG)  

We:  
- Performed **Exploratory Data Analysis (EDA)**  
- Identified **trends & patterns** in stock price movements  
- Calculated **moving averages & volatility**  
- Conducted **correlation analysis** between stock prices  
- Built a **Machine Learning model** to predict closing prices  

---

## 🛠 Tools & Libraries Used  
- **Python**: pandas, numpy  
- **Visualization**: matplotlib, seaborn, plotly  
- **Machine Learning**: scikit-learn  
- **Environment**: JupyterLab  

---

## 📊 Dataset  
- Historical stock price data for **AAPL, MSFT, NFLX, GOOG**  
- Columns: `Date, Open, High, Low, Close, Adj Close, Volume`  
- Time period: ~3 months  
- No missing values  

---

## 🔎 Exploratory Data Analysis (EDA)  
- Line charts for stock prices over time  
- Distribution of closing prices  
- Volume analysis by ticker  
- Correlation heatmap  

---

## 📈 Moving Averages & Volatility  
- 20-day moving average calculated for each stock  
- Volatility measured using **standard deviation of daily returns**  

---

## 🔗 Correlation Analysis  
- Correlation matrix & heatmap  
- Found strongest correlation pair among stocks  

---

## 🤖 Machine Learning Model  
- **Model Used**: Linear Regression  
- **Features**: Open, High, Low, Volume  
- **Target**: Close Price  
- **Performance**:  
  - R² = **0.9994**  
  - MSE = **4.36**  
- ✅ Very strong predictive power  

---

## 📊 Key Insights  
- 📉 The stock with the **highest volatility** was: **NFLX**  
- 🔗 The **most correlated pair** of stocks were: **AAPL & MSFT** (correlation ≈ 0.95)  
- 🤖 The **ML model** achieved **R² = 0.9994** and **MSE = 4.36**, meaning it predicted extremely well  
- 📈 The stock with the **strongest upward trend** was: **MSFT**  

---

## 📂 Project Structure  
