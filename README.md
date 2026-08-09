# AI Stock Assistant

An **offline-first fintech AI project** that combines **computer vision**, **LLMs**, and **time-series forecasting** on real stock data.

The repository is split into two notebook-driven components:

1. **AI Chatbot** – Given a retail product image, identify the most likely **brand/company/ticker** and optionally call an **LLM (Gemini)** for descriptive metadata.
2. **AI Price Prediction** – Train and evaluate **LSTM** and classical baseline models on static **OHLCV** CSVs to produce offline forecasts and plots.

> No backend services required. Built as a portfolio-ready demo for graduate admissions / quant & data roles. This project is **not** financial advice.

---

## What this demonstrates about me

- Framing an end-to-end **fintech problem** from raw inputs (product images, OHLCV CSVs) to actionable outputs (company mapping, price forecasts).
- Working with **real stock data** across markets (Indonesia: BBCA, BBRI; US: AAPL, AMZN).
- Implementing and comparing **LSTM** models against classical baselines (e.g. Linear Regression, SVR, tree-based models).
- Integrating **LLM APIs** (Gemini) in an **offline-first** notebook workflow, with an easy fallback to fully offline behavior.
- Presenting results via clear visualizations that can be used in CVs, portfolios, and interview discussions.

---

## Repository structure

```bash
ai-stock-assistant/
├─ chabot/                  # AI Chatbot: product image → brand/company/ticker
│  ├─ ai_seeds.ipynb        # main chatbot notebook
│  ├─ api_key.env           # sample env file for LLM API key
│  └─ test/                 # sample product images
│
└─ price_prediction/        # LSTM & baseline models for price prediction
   ├─ trading_price_analysis_LSTM.ipynb
   ├─ dataset/              # Indonesia: BBCA, BBRI (2020–2025)
   ├─ dataset_030625/       # US: AAPL, AMZN
   └─ sample/               # sample BBCA heads
```

Each subfolder has its own `README.md` with more detailed setup instructions.

---

## Quick start

### 1. Create a virtual environment

```bash
python -m venv .venv
source .venv/bin/activate  # On Windows use: .venv\\Scripts\\activate

# Either install dependencies per-component as described in the sub-READMEs
# or use a consolidated requirements file if you add one.
```

### 2. Run the AI Chatbot

```bash
cd chabot

# Optional: enable Gemini/LLM support
# (see chabot/README.md for the latest environment variable names)

jupyter notebook ai_seeds.ipynb
```

High-level flow:

1. Load an image from `test/`.
2. (Optional) Call an LLM (Gemini) to infer brand/company candidates from the image.
3. Return a compact JSON-like result with brand/company/ticker and a confidence score.

You can also run the notebook in a **fully offline** mode by skipping any LLM calls and using simple filename/keyword mappings.

### 3. Run the Price Prediction LSTM

```bash
cd ../price_prediction
jupyter notebook trading_price_analysis_LSTM.ipynb
```

The notebook will:

- Load OHLCV data from the `dataset/` and `dataset_030625/` folders.
- Perform basic feature engineering (e.g. scaling, simple returns/moving averages where applicable).
- Train an **LSTM** model alongside classical baselines (Linear Regression, SVR, RandomForest, GradientBoosting).
- Evaluate models using metrics such as **MAE**, **MSE/RMSE**, and **R²**.
- Plot train/test predictions versus actual prices.

---

## Datasets included

- **Indonesia**: `dataset/BBCA_2020-2025.csv`, `dataset/BBRI_2020-2025.csv`  
- **US**: `dataset_030625/AAPL.csv`, `dataset_030625/AMZN.csv`  
- **Samples**: `sample/BBCA_head.csv` (small preview of the BBCA dataset)

Expected schema for the OHLCV CSVs:

```text
date,open,high,low,close,volume
```

---

## Results & evaluation

- The **chatbot** component returns structured outputs (brand/company/ticker + confidence) that are easy to screenshot or export as JSON-like summaries for your portfolio.
- The **price prediction** component reports standard regression metrics (MAE, MSE/RMSE, R²) and produces plots comparing predicted vs. actual prices on hold-out test sets.
- These outputs are suitable for inclusion in:
  - Graduate school applications
  - GitHub portfolio READMEs
  - Interview slide decks or Jupyter exports

For detailed numbers and visualizations, refer directly to the notebooks in each subfolder.

---

## Limitations & ethics

- This project is for **educational and portfolio** purposes only; it does **not** constitute financial advice.
- No transaction costs, slippage, or market impact are modeled.
- Models are trained on historical daily data and are **not** production trading systems.

---

## Notes

- The notebooks were originally authored for Colab and run locally as well. Remove or skip any Colab-specific cells if present.
- Export charts and prediction tables from the notebooks to include in your **CV, personal website, or GitHub profile**.
- Consider pairing this repo with your `computational-finance-lab` project to showcase both **practical ML** and **theoretical quant finance** skills.