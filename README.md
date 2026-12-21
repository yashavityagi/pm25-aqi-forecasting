# Short-Horizon AQI and PM2.5 Forecasting for Indian Cities

![Python](https://img.shields.io/badge/Python-3.10%2B-blue) ![Jupyter](https://img.shields.io/badge/Notebook-Jupyter-orange) ![scikit-learn](https://img.shields.io/badge/ML-scikit--learn%20%7C%20XGBoost-green)

Forecasting daily air quality 1, 3 and 7 days ahead across 123 Indian locations, with strictly chronological evaluation.

[Final report](docs/final/final-report.pdf) · [Slides](docs/final/final-slides.pptx) · [Proposal](docs/proposal/IML_Project_Proposal.pdf)

## Contents

[About](#about) · [Key findings](#key-findings) · [Method](#method) · [Repository structure](#repository-structure) · [Getting started](#getting-started) · [Limitations](#limitations) · [Team](#team) · [Acknowledgements](#acknowledgements)

## About

Daily air-quality bulletins describe today, but health advisories need tomorrow. This project asks how forecast skill changes with horizon, whether nonlinear models and richer features reliably beat simple baselines, and whether average gains hold on severe-pollution days.

It has two parts: an **AQI study** (the main analysis) and a **PM2.5-equivalent study** on days when PM2.5 is the only prominent pollutant.

Built by Group 19 for AI201 (Introduction to Machine Learning), IIIT Delhi, Monsoon 2026.

## Key findings

AQI study, test RMSE (lower is better), January–April 2025:

| Model | 1 day | 3 days | 7 days |
|---|---|---|---|
| Persistence | 35.08 | 47.59 | 49.78 |
| Lasso | 31.52 | 38.67 | 39.61 |
| Random Forest | 31.33 | 38.15 | 38.61 |
| XGBoost | 31.25 | 38.25 | 39.50 |

- Learned models beat persistence at every horizon, by about 11%, 20% and 21%.
- XGBoost improves on the best linear model by only about 1% or less.
- Observed weather helps mainly at short horizons.
- All models under-predict severe episodes (AQI ≥ 300).

## Method

- **Data:** [India AQI dataset](https://www.kaggle.com/datasets/bhautikvekariya21/air-quality-dataset-indian-cities-2022-2025/data) (April 2022 – April 2025) with ERA5 weather from Open-Meteo.
- **Features:** AQI history, calendar, prominent pollutant, location, state context and weather.
- **Models:** persistence, climatology, Linear, Ridge, Lasso, Random Forest, XGBoost and an alert classifier.
- **Evaluation:** train before July 2024, validate July–December 2024, test January–April 2025, with block-bootstrap confidence intervals.

## Repository structure

```
├── main/                 AQI study
│   ├── final code iml.ipynb
│   └── results/
├── companion/            PM2.5-equivalent study
│   ├── pm25_forecasting.ipynb
│   ├── area_coords.csv
│   └── results/
├── docs/                 proposal, progress and final reports, slides
└── requirements.txt
```

## PM2.5 results

![PM2.5 test metrics](companion/results/pm25_test_metrics.png)

![Predicted vs actual PM2.5](companion/results/pm25_pred_vs_actual.png)

## Getting started

```bash
git clone https://github.com/yashavityagi/pm25-aqi-forecasting.git
cd pm25-aqi-forecasting
pip install -r requirements.txt
jupyter lab
```

Download the dataset from Kaggle and save a copy as:

- `main/dataset 1.csv` for `main/final code iml.ipynb`
- `companion/dataset1.csv` for `companion/pm25_forecasting.ipynb`

Run all cells from top to bottom. Weather data is fetched from Open-Meteo, so an internet connection is needed. In the main notebook, keep `FAST_MODE = False` to reproduce the reported run.

## Limitations

The dataset has no measured PM2.5. The target is derived from AQI, only on days when PM2.5 is the sole prominent pollutant (about 25% of location-days). The test window has no monsoon or Diwali. This is a research project, not an operational forecasting service.

## Team

- Rashmi Sinha: data preprocessing, weather merge, feature engineering
- Yashavi Tyagi: baselines and regularised linear models
- Parth: Random Forest, XGBoost, alert classifier, ablations
- Tapas Dev Yadav: evaluation framework, error analysis, PM2.5 study

## Acknowledgements

Air-quality data from the Kaggle India AQI dataset, based on CPCB bulletins. Weather data from ERA5 via [Open-Meteo](https://open-meteo.com/).
