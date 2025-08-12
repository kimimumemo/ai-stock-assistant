# AI Seeds Project

A portfolio-ready, **offline-first** fintech AI project with two components:

1. **AI Chatbot** — Identify the most likely publicly listed company from a retail product image and (optionally) query an LLM (Gemini) for metadata. Uses your local images in `chatbot/test/`.  
2. **AI Price Prediction** — Train and evaluate baseline models (including **LSTM**) on static OHLCV CSVs to produce offline predictions and plots.

> Designed for graduate admissions review (HKU/NUS). No backend services required. Not financial advice.

## Repository Structure
```
ai_seeds/
├─ chatbot/
│  ├─ ai_seeds.ipynb
│  ├─ api_key.env            # env file for Gemini
│  └─ test/                  # sample product images
│
└─ price_prediction/
   ├─ trading_price_analysis_LSTM.ipynb
   ├─ dataset/               # Indonesia: BBCA, BBRI (2020–2025)
   ├─ dataset_030625/        # US: AAPL, AMZN
   └─ sample/                # sample BBCA heads
```

## Quick Start

### Create a virtual environment
```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt  # optional global; or install per-notebook
```

### Run the Chatbot notebook
```bash
cd chatbot
# Optional: enable Gemini (rename api_key.env -> .env and add GEMINI_API_KEY)
# Then open the notebook:
jupyter notebook ai_seeds.ipynb
```

### Run the Price Prediction notebook
```bash
cd ../price_prediction
jupyter notebook trading_price_analysis_LSTM.ipynb
```

## Datasets Included
- **Indonesia**: `dataset/BBCA_2020-2025.csv`, `dataset/BBRI_2020-2025.csv`  
- **US**: `dataset_030625/AAPL.csv`, `dataset_030625/AMZN.csv`

## Notes
- The notebooks were originally authored for Colab; they run locally as well. Remove/skip Colab-specific lines if present.
- Results (charts/predictions) can be exported from the notebooks to support your CV/portfolio.