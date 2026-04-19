# ClimatePulse: Climate Trend Analyzer

ClimatePulse is a data science project for climate trend analysis, anomaly detection, forecasting, and visualization.

## Features

- Synthetic climate data generation
- Data preprocessing and feature engineering
- Anomaly detection (IQR and Z-score based)
- Forecasting with Prophet
- Interactive Streamlit dashboard
- Jupyter notebook for exploration

## Project Structure

- `main.py`: End-to-end pipeline runner
- `src/`: Core modules (preprocessing, features, anomalies, forecasting, visualization)
- `app/app.py`: Streamlit dashboard
- `notebooks/climate_data_exploration.ipynb`: EDA notebook
- `data/raw/`: Raw datasets
- `data/processed/`: Processed outputs

## Setup

From project root:

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip install streamlit
```

## Generate Data

```powershell
.\venv\Scripts\python -m src.generate_data
```

This creates:

- `data/raw/climate_data.csv`

## Run Pipeline

```powershell
.\venv\Scripts\python main.py
```

## Run Streamlit App

```powershell
.\venv\Scripts\python -m streamlit run app\app.py
```

## Notes

- Use module mode (`python -m ...`) when running scripts under `src` to avoid import path issues.
- If Prophet or Streamlit errors occur, ensure commands run with the same `venv` interpreter.
