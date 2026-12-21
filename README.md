# Short-Horizon PM2.5 and AQI Forecasting for Indian Cities

Can we forecast air quality 1, 3 and 7 days ahead better than assuming tomorrow will look like today?

Group 19 project for AI201 (Introduction to Machine Learning), IIIT Delhi, Monsoon 2026.

## Key findings (AQI study)

Test period: January–April 2025, 123 locations, used once.

- Learned models beat persistence at every horizon, by about 11% (1 day), 20% (3 days) and 21% (7 days) in RMSE.
- Nonlinear models add at most about 1% over the best regularised linear model.
- Observed weather helps mainly at short horizons.
- All models under-predict severe episodes (AQI ≥ 300).

## What is in this repository

| Path | Contents |
|---|---|
| `companion/pm25_forecasting.ipynb` | PM2.5-equivalent forecasting notebook |
| `companion/area_coords.csv` | Coordinates for the 123 locations |
| `companion/results/` | PM2.5 result tables and figures |
| `main/results/` | AQI result tables |
| `docs/` | Proposal, progress report, final report and slides |

The main AQI notebook is not published here, so the AQI results cannot be reproduced from this repository alone.

![PM2.5 test metrics](companion/results/pm25_test_metrics.png)

![Predicted vs actual PM2.5](companion/results/pm25_pred_vs_actual.png)

## Running the PM2.5 notebook

1. Download the [India AQI dataset](https://www.kaggle.com/datasets/bhautikvekariya21/air-quality-dataset-indian-cities-2022-2025/data) and save it as `companion/dataset1.csv`.
2. Install dependencies with `pip install -r requirements.txt` (Python 3.10+).
3. Run `jupyter lab`, open the notebook and run all cells. Weather data is fetched from Open-Meteo, so you need an internet connection.

## Limitations

The dataset has no measured PM2.5. The target is derived from AQI, only on days when PM2.5 is the sole prominent pollutant (about 25% of location-days). The test window has no monsoon or Diwali. This is a research project, not an operational forecasting service.

## Team

- Rashmi Sinha: data preprocessing, weather merge, feature engineering
- Yashavi Tyagi: baselines and regularised linear models
- Parth: Random Forest, XGBoost, alert classifier, ablations
- Tapas Dev Yadav: evaluation framework, error analysis, PM2.5 study
