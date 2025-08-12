# AI Price Prediction — LSTM & Baselines (Static)

Train and evaluate price prediction models **offline** on static CSV datasets.  
The main notebook is `trading_price_analysis_LSTM.ipynb`.

## Datasets
- `dataset/BBCA_2020-2025.csv`, `dataset/BBRI_2020-2025.csv`
- `dataset_030625/AAPL.csv`, `dataset_030625/AMZN.csv`
- `sample/BBCA_head.csv` (small head preview)

Expected schema:
```
date,open,high,low,close,volume
```

## Setup
```bash
python -m venv .venv && source .venv/bin/activate
pip install pandas numpy matplotlib seaborn scikit-learn tensorflow
jupyter notebook trading_price_analysis_LSTM.ipynb
```

## Methods in the notebook
- **Feature engineering:** scaling (MinMax), basic returns/moving averages (where applicable)
- **Models:** LSTM (Keras/TensorFlow), plus classical baselines (Linear Regression, SVR, RandomForest, GradientBoosting)
- **Metrics:** MAE, MSE/RMSE, R²
- **Visualization:** Matplotlib/Seaborn plots for trends and predictions

## Outputs
- Plots of train/test predictions vs. actuals
- Printed metric summaries in the notebook

> This notebook is for demonstration/portfolio purposes only and does **not** constitute financial advice.