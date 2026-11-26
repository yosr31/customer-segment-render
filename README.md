# Customer Churn & Segmentation Dashboard

Dash + Plotly dashboard for customer churn, segmentation, and churn-model exploration.

## Run locally

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python churn_dashboard.py
```

Open http://127.0.0.1:8050

## Deploy on Render

This folder includes `render.yaml` and `Procfile`. Push the contents of this folder to GitHub, then in Render choose **New → Blueprint** and connect the repository. Alternatively create a Web Service with build command `pip install -r requirements.txt` and start command `gunicorn churn_dashboard:server`.

Keep all CSV files beside `churn_dashboard.py`; the app reads them using paths relative to its own file.
