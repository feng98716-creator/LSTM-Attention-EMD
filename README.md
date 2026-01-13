# EMD–Attention–LSTM for Household Load Forecasting

This repository implements a short-term residential electricity load forecasting model based on EMD, LSTM, and a temporal attention mechanism.

## Dataset

The experiments use the Individual Household Electric Power Consumption dataset from the UCI Machine Learning Repository:
http://archive.ics.uci.edu/ml/datasets/Individual+household+electric+power+consumption

## Data Processing

Data preprocessing (aggregation, missing value handling, sliding window construction, and normalization) is partly based on the implementation in:
https://github.com/chandimap/LSTM-To-Predict-Household-Electric-Power-Consumption

On this basis, EMD decomposition and attention-based modeling are further incorporated.

## Model

The proposed framework first applies EMD to decompose the load sequence, then uses an attention-enhanced LSTM to capture temporal dependencies and improve interpretability.
