# 🛒 Walmart Sales Forecasting

## 📌 Overview
This project focuses on forecasting Walmart weekly sales using multiple time-series and machine learning models.

## 🎯 Objectives
- Forecast weekly sales for next 12 weeks
- Compare traditional and deep learning models
- Analyze seasonal and holiday effects

---

## 📊 Dataset
- Walmart Sales Dataset
- 45 Stores
- Weekly Data

---

## 🧠 Models Used
- ARIMA (1,1,1)
- Prophet-style decomposition
- LSTM / RNN (NumPy implementation)
- Weighted Ensemble Model

---

## 📈 Key Results

| Model          | RMSE ($M) | MAE ($M) | MAPE (%) |
|----------------|----------|----------|----------|
| ARIMA          | 1.835    | 1.345    | 3.00     |
| Prophet Style  | 0.684    | 0.538    | 1.17     |
| LSTM / RNN     | 1.853    | 1.406    | 3.13     |
| Ensemble       | 0.796    | 0.639    | 1.41     |

---

## 🎄 Insights
- Holiday sales increase by **+X%**
- Strong yearly seasonality (52 weeks)
- Ensemble model performs best

---

## 📊 Visualizations

### 📌 Forecast Dashboard
![Dashboard](outputs/walmart_sales_forecast_dashboard.png)

### 🏪 Store Analysis
![Store](outputs/walmart_store_holiday_analysis.png)

---

## ⚙️ Installation

```bash
git clone https://github.com/your-username/walmart-sales-forecasting.git
cd walmart-sales-forecasting
pip install -r requirements.txt