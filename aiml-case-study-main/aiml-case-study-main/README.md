# 🌫️ Air Quality Forecasting using Machine Learning

Predicting atmospheric pollutants like **CO (Carbon Monoxide)** and **NOx (Nitrogen Oxides)** using time-series sensor data and regression models. This project provides early-warning forecasts to aid environmental decision-making and public health advisories.

---

## 📊 Dataset

- **Source**: [UCI Air Quality Dataset](https://archive.ics.uci.edu/ml/datasets/Air+Quality)
- **Size**: 9,358 hourly readings (March 2004 – April 2005)
- **Features**: CO(GT), PT08.S1 (CO Sensor), NMHC(GT), C6H6(GT), NOx(GT), NO2(GT), Temperature, Humidity, etc.

---

## 🎯 Project Goal

To build models that forecast **pollutant concentrations (CO, NOx)** using the past 24-hour time-series data. This can help in:

- Early detection of harmful pollutant spikes
- Guiding pollution control strategies
- Informing public health warnings

---

## 🧠 Models Used

- **Random Forest Regressor**
- (Optional): LSTM / XGBoost (you can add later)

---

## 📈 Results (Sample)

| Metric      | CO Forecast | NOx Forecast |
|-------------|-------------|--------------|
| R² Score    | 0.76        | 0.69         |
| RMSE        | 0.81        | 1.04         |

---


   
