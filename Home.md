
## **🧾 Walmart Sales Forecasting Project**
📖**Overview**

This project focuses on forecasting future sales using Walmart’s historical sales data.
The main goal is to analyze sales trends over time and predict future performance using time series forecasting and machine learning regression models.

The project explores different techniques such as rolling averages, seasonal decomposition, and advanced models like XGBoost and LightGBM to improve prediction accuracy.

📊 **Objectives**

Predict future sales based on historical sales data

Create time-based features (day, month, year, lag values)

Analyze and visualize sales trends

Apply regression models for forecasting

Compare model performance using time-aware validation

🧠**Key Concepts Covered**

Time Series Forecasting

Regression Analysis

Feature Engineering (time-based & lag features)

Rolling Mean and Seasonal Decomposition

Model Evaluation (RMSE, MAE, R²)

XGBoost and LightGBM Implementation

🛠️ **Tools & Libraries**

Python 🐍

Pandas → Data handling & preprocessing

Matplotlib / Seaborn → Data visualization

Scikit-learn → Regression models & metrics

XGBoost / LightGBM → Advanced machine learning models

🧩**Project Workflow**

1️⃣ **Data Preprocessing**

Load Walmart sales dataset

Handle missing values

Convert Date column to datetime

Extract day, month, year features

Create lag features (lag_1, lag_7, etc.)

**2️⃣ Exploratory Data Analysis (EDA)**

Visualize sales patterns and seasonality


3️⃣ **Feature Engineering**

Generate rolling averages to smooth fluctuations

Apply seasonal decomposition to separate trend, seasonality, and residuals

4️⃣ **Model Development**

Split data using time-aware validation (train/test split based on time)

Train regression models ( XGBoost, LightGBM)

Tune hyperparameters for better performance

5️⃣**Evaluation**

Compare models using  MSE ,MAE, and R² scores

Visualize Actual vs Predicted sales over time

📈 **Results**

Built a reliable forecasting model using historical data

Improved accuracy using lag features and rolling averages

Visualized clear sales patterns and seasonal effects

Demonstrated that XGBoost / LightGBM outperformed traditional regression models