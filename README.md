# Demand Forecasting using Machine Learning

## 📌 Project Overview

This project focuses on forecasting product demand using machine learning techniques on time-series retail sales data. The goal is to predict future sales demand for a specific store-item combination using historical sales patterns.

The project explores both:

* **Recursive Forecasting**
* **Direct Forecasting**

to compare different forecasting strategies and understand their strengths and limitations.

---

## 📂 Dataset

Dataset used:
[Store Item Demand Forecasting Challenge - Kaggle](https://www.kaggle.com/competitions/demand-forecasting-kernels-only/data)

* 5 years of daily sales data (2013–2017)
* 50 items
* 10 stores

For this project:

* Store = 1
* Item = 1

were selected to simplify analysis and model experimentation.

---

## 🔍 Exploratory Data Analysis (EDA)

Key observations from EDA:

* No missing values in the original dataset
* Strong weekly and yearly seasonality patterns
* Long-term growth trend in sales
* Date column converted from string to datetime format

These insights guided the feature engineering process.

---

## ⚙️ Feature Engineering

The following features were created:

### Time-based Features

* Day
* Month
* Year
* Day of Week
* Quarter
* Weekend Indicator

### Lag Features

* Lag 7
* Lag 30

### Rolling Statistics

* Rolling Mean 7
* Rolling Mean 30

---

## 🤖 Models Used

The following regression models were trained and evaluated:

* Linear Regression
* Random Forest Regressor
* XGBoost Regressor
* LightGBM Regressor

---

## 📊 Evaluation Metrics

Models were evaluated using:

* MAE (Mean Absolute Error)
* RMSE (Root Mean Squared Error)
* MAPE (Mean Absolute Percentage Error)

---

## 🏆 Best Model

XGBoost achieved the best overall performance.

### XGBoost Metrics

* MAE: 4.02
* RMSE: 5.11
* MAPE: 20.60%

---

## 🔁 Recursive Forecasting

Recursive forecasting was implemented to generate continuous future predictions.

### Advantages

* Can generate full future sequences
* Useful for long-range forecasting

### Limitations

* Errors accumulate over time

---

## 🎯 Direct Forecasting

Direct forecasting was implemented using separate XGBoost models for:

* 1-day prediction
* 7-day prediction
* 30-day prediction

### Advantages

* Avoids error accumulation
* Better horizon-specific forecasting

### Limitations

* Requires multiple models
* Cannot generate full future sequences directly

---

## 📈 Hyperparameter Tuning

XGBoost hyperparameters were optimized using:

* RandomizedSearchCV
* TimeSeriesSplit cross-validation

---

## 📌 Key Learnings

Through this project, I learned:

* Time-series forecasting workflows
* Feature engineering for sequential data
* Recursive vs Direct forecasting strategies
* Model evaluation and comparison
* Hyperparameter tuning
* Preventing data leakage using time-based splits

---

## 🚀 Future Improvements

Potential future enhancements:

* Use all store-item combinations
* Add holiday and promotion features
* Explore deep learning models (LSTM)
* Deploy as an API/dashboard

---

## 🛠️ Tech Stack

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-learn
* XGBoost
* LightGBM

---
