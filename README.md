# chili-price-forecasting-west-sumatra
Time series forecasting of daily red chili prices in West Sumatra (2020–2025) using SARIMA, Prophet, and XGBoost.
# Forecasting Daily Red Chili Prices in West Sumatra (2020–2025)

## About This Project

This project analyzes and forecasts daily red chili prices in West Sumatra, Indonesia, from January 2020 to December 2025.

The study investigates historical price movements and evaluates whether external variables, particularly weather conditions and holidays, can improve forecasting accuracy.

The project combines economic analysis, time series forecasting, and machine learning techniques.

## Research Objectives

- Analyze trends and seasonal patterns in red chili prices.
- Compare the forecasting performance of different models.
- Examine whether weather and holiday variables improve prediction accuracy.
- Identify the best-performing model for forecasting.

## Dataset

- Period: January 2020 – December 2025
- Frequency: Daily
- Total observations: 2,192 days
- Variables: Red chili prices, rainfall, temperature, and calendar features.

## Methodology

The following models were evaluated:

1. Naive Forecast
2. SARIMA / SARIMAX
3. Prophet
4. XGBoost

Model evaluation used:
- MAE (Mean Absolute Error)
- RMSE (Root Mean Squared Error)
- MAPE (Mean Absolute Percentage Error)

Validation method: Rolling-Origin Validation with a 30-day forecasting horizon.

## Key Findings

SARIMA without external variables achieved the best forecasting performance.

| Metric | Result |
|---|---:|
| MAE | 11,806.33 |
| RMSE | 15,996.09 |
| MAPE | 15.77% |

The results indicate that adding external variables does not necessarily improve forecasting accuracy.

## Tools & Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Statsmodels
- Prophet
- XGBoost
- Scikit-learn

## Project Team

**Group 8 – Pengantar Ekonomi Data Science**

- Tsabita Ramadhani
- Haykal Fajry
- Michel
- Ilhamdi Putra

Universitas Andalas – Faculty of Economics and Business

## Notebook

See the complete analysis and implementation in the `.ipynb` notebook available in this repository.

---

This project was developed as part of an academic assignment to explore the application of data science and forecasting methods in economic analysis.
