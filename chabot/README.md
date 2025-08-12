# AI Chatbot (Static, Notebook)

Identify the most likely **brand/company/ticker** from a retail product image using a **notebook-driven** pipeline.  
Images are provided in `test/`. Optional LLM (Gemini) support is available via environment key.

## Files
- `ai_seeds.ipynb` — main notebook
- `api_key.env` — sample environment file; rename to `.env` and set `LLM_API_KEY=...` if you want LLM features
- `test/` — sample images

## Setup
```bash
python -m venv .venv && source .venv/bin/activate
pip install python-dotenv google-generativeai pillow
jupyter notebook ai_seeds.ipynb
```

## How it works (typical flow)
1. Load an image from `test/`.
2. (Optional) Use **Gemini** to infer brand/company candidates from the image.
3. Return a compact JSON-like result with brand/company/ticker and a confidence score.

> If you prefer a fully offline demo, skip the Gemini step and use a simple filename/keyword mapping inside the notebook.

## Environment
- If using Gemini, create a `.env` file in the same folder with:
```
LLM_API_KEY=your_api_key_here
```
