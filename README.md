# 📊 Sales Forecasting using Time Series & Machine Learning

## 📌 Overview
This project focuses on forecasting sales using both statistical and machine learning approaches. It compares ARIMA (time-series model) with XGBoost (ML model) to understand demand patterns and improve prediction accuracy.

---

## 🎯 Objective
- Predict future sales based on historical data  
- Capture trends, seasonality, and short-term demand patterns  
- Compare performance of statistical vs ML models  

---

## 📂 Dataset
- Multi-year retail sales dataset (daily aggregated)  
- Data includes:
  - Date
  - Sales  

⚠️ Note: Original dataset not fully shared due to size constraints.

---

## 🛠️ Approach

### 1. Data Preparation
- Converted date column to datetime format  
- Aggregated sales at daily level  
- Sorted data chronologically  

---

### 2. Exploratory Data Analysis
- Visualized overall sales trend  
- Identified:
  - High volatility
  - Sudden spikes (event-driven demand)
  - Weak long-term trend  

---

### 3. Time Series Model (ARIMA)
- Used ARIMA to capture temporal dependencies  
- Suitable for trend-based forecasting  

---

### 4. Machine Learning Model (XGBoost)
Feature engineering included:
- Time-based features (month, week, day)
- Lag features (lag_1, lag_2, lag_7)
- Rolling statistics (mean, standard deviation)

---

### 5. Model Evaluation
- Used RMSE (Root Mean Squared Error)  
- Compared ARIMA vs XGBoost performance  

---

## 📊 Results & Insights

- XGBoost outperformed ARIMA in capturing short-term variations  
- Both models captured baseline trends effectively  
- Models struggled with sudden spikes due to missing external variables (e.g., promotions, holidays)  

---

## 📈 Visualizations

### Sales Trend
![Sales Trend](outputs/sales_trend.png)

### ARIMA Forecast vs Actual
![ARIMA](outputs/arima_forecast.png)

### XGBoost Forecast vs Actual
![XGBoost](outputs/xgboost_forecast.png)

### Feature Importance
![Feature Importance](outputs/feature_importance.png)

---

## 💡 Key Learnings
- Feature engineering plays a critical role in time-series forecasting  
- ML models can outperform traditional methods when data is complex  
- External variables significantly impact forecasting accuracy  
- Model evaluation is essential to avoid overfitting/underfitting  

---

## 🚀 Business Impact
- Enables better demand planning and inventory management  
- Improves decision-making under uncertainty  
- Highlights importance of incorporating external business drivers  

---

## ⚠️ Limitations
- No external variables (promotions, holidays) included  
- High volatility reduces prediction accuracy  
- Model performance can improve with richer data  

---

## 🛠️ Tech Stack
- Python (Pandas, NumPy)
- XGBoost
- Statsmodels (ARIMA)
- Matplotlib

---

## 👨‍💻 Author
Rajat Yadav  
M.Sc. Analytics, TISS Mumbai
