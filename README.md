# CIPLA Stock Price Prediction using LSTM

## Overview
Multivariate time-series forecasting model using LSTM to predict the next 5 days of CIPLA stock features.

## Features Used
10 numerical stock features were used after removing the Trades column due to high missing values.

## Model Details
- Input Steps = 10
- Output Steps = 5
- Overlap = 5
- Batch Size = 4
- LSTM Hidden Units = 64 (Layers = 1)
- Loss Function = MSELoss
- Optimizer = Adam
- Learning Rate = 0.0001

## Results
The model produced accurate 5-day forecasts, achieving strong predictive performance on major price-related stock features.
