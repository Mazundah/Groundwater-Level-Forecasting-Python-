# Groundwater-Level-Forecasting-Python-
Python project for forecasting groundwater levels using a simple time‑series model
# Groundwater Level Forecasting

This project uses Python to analyse a small groundwater level dataset and build a simple forecasting model. It demonstrates basic skills in time-series analysis, data cleaning, and visualisation.

## What the project does
- Loads a CSV file with daily groundwater levels
- Cleans and prepares the data
- Builds a simple forecasting model using linear regression
- Predicts groundwater levels for the next 7 days
- Plots the results for easy interpretation

## Tools used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## How to run
1. Install the required libraries:
2. Run the script:

## Why I built this
I have worked with groundwater and hydrological datasets in my engineering career. This project shows how I can apply Python and data science techniques to analyse and forecast groundwater levels, which is useful for monitoring aquifers, planning abstractions, and supporting water resource decisions.
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
from sklearn.linear_model import LinearRegression

# Load dataset (replace with your own CSV if needed)
df = pd.read_csv("groundwater_data.csv")

# Ensure correct types
df["date"] = pd.to_datetime(df["date"])
df = df.sort_values("date")

# Prepare data
df["day"] = np.arange(len(df))  # simple index for modelling
X = df["day"].values.reshape(-1, 1)
y = df["groundwater_level"].values

# Train model
model = LinearRegression()
model.fit(X, y)

# Predict next 7 days
future_days = np.arange(len(df), len(df) + 7).reshape(-1, 1)
future_pred = model.predict(future_days)

# Plot
plt.figure(figsize=(12, 6))
plt.plot(df["date"], df["groundwater_level"], label="Observed Levels")
plt.plot(
    pd.date_range(df["date"].iloc[-1], periods=8, freq="D")[1:],
    future_pred,
    label="Forecasted Levels",
    linestyle="--",
    color="orange"
)
plt.xlabel("Date")
plt.ylabel("Groundwater Level (m)")
plt.title("Groundwater Level Forecasting")
plt.legend()
plt.grid(True)
plt.show()
date,groundwater_level
2024-01-01,12.3
2024-01-02,12.4
2024-01-03,12.5
2024-01-04,12.6
2024-01-05,12.7
2024-01-06,12.8
2024-01-07,12.9
2024-01-08,13.0
2024-01-09,13.1
2024-01-10,13.2
