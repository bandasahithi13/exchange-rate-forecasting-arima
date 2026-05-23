# Exchange Rate Forecasting using ARIMA and Exponential Smoothing

This repository contains a time series forecasting project focused on predicting exchange rates using ARIMA and Exponential Smoothing techniques. The project includes data preprocessing, exploratory data analysis (EDA), parameter tuning, forecasting, diagnostics, and comparative model evaluation.

## File Included
- Time Series.ipynb – Complete time series forecasting workflow implemented in Jupyter Notebook

---

# Project Objective

The objective of this project is to forecast future exchange rates using historical currency exchange data by applying:
- ARIMA (AutoRegressive Integrated Moving Average)
- Exponential Smoothing

The project also compares model performance using forecasting evaluation metrics.

---

# Dataset Overview

The dataset:
- `exchange_rate.csv`

## Dataset Features
- Date column
- Exchange rate values:
  - USD to Australian Dollar exchange rates over time

The dataset is used for:
- Time series analysis
- Trend analysis
- Forecasting future exchange rates

---

# Part 1: Data Preparation & Exploration

## 1. Data Loading
- Loaded dataset using Pandas
- Parsed date column into datetime format
- Set date column as time series index

---

# 2. Initial Exploration

Performed exploratory time series analysis to understand:
- Trends
- Seasonality
- Fluctuations
- Anomalies

## Visualizations Used
- Time series line plots
- Trend visualizations
- Rolling statistics plots

---

# 3. Data Preprocessing

Prepared the dataset for forecasting analysis.

## Steps Included
- Handling missing values
- Detecting anomalies
- Removing inconsistencies
- Ensuring stationarity where required

---

# Part 2: ARIMA Model Building

## 1. Parameter Selection

Used:
- ACF (AutoCorrelation Function)
- PACF (Partial AutoCorrelation Function)

to estimate ARIMA parameters:
- p = autoregressive order
- d = differencing order
- q = moving average order

---

# 2. Model Fitting

Built and trained ARIMA model using selected parameters.

## Workflow
- Stationarity testing
- Differencing if necessary
- ARIMA model fitting

---

# 3. Residual Diagnostics

Analyzed residuals to validate model assumptions.

## Diagnostics Included
- Residual plots
- Residual distribution analysis
- White noise checking

---

# 4. Forecasting

Generated future exchange rate predictions.

## Visualization
- Actual vs Predicted values
- Forecast trend plots
- Confidence interval visualization

---

# Part 3: Evaluation & Comparison

## 1. Error Metrics

Evaluated forecasting performance using:
- MAE (Mean Absolute Error)
- RMSE (Root Mean Squared Error)
- MAPE (Mean Absolute Percentage Error)

---

# 2. Model Comparison

Compared:
- ARIMA
- Exponential Smoothing

## Analysis Included
- Forecast accuracy
- Stability
- Trend capturing ability
- Advantages and limitations

---

# 3. Conclusion

Summarized findings regarding:
- Best performing forecasting model
- Practical implications in exchange rate prediction
- Time series modeling effectiveness

---

# Technologies & Libraries Used
- Python 3
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels
- Scikit-learn
- Jupyter Notebook

---

# Time Series Concepts Covered
- Time Series Analysis
- Forecasting
- ARIMA Modeling
- Exponential Smoothing
- Stationarity
- ACF & PACF Analysis
- Residual Diagnostics
- Forecast Evaluation Metrics

---

# Learning Outcomes
This project helped develop understanding of:
- Time series forecasting techniques
- ARIMA parameter tuning
- Trend and seasonality analysis
- Forecast evaluation
- Residual diagnostics
- Real-world financial forecasting

---

# Conclusion
The project demonstrates how ARIMA and Exponential Smoothing techniques can be effectively applied for exchange rate forecasting and comparative time series analysis.

---

# Future Scope
- Seasonal ARIMA (SARIMA)
- Prophet forecasting model
- Deep learning forecasting models
- Multivariate time series analysis
- Real-time currency forecasting systems

---

# Author
Sahithi