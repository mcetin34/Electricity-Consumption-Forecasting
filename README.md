# Electricity Demand Forecasting with XGBoost

Hourly electricity demand forecasting for PJM East (2002–2018). This educational project uses historical observations, not a live electricity feed.

## Dataset

[Hourly Energy Consumption (Kaggle)](https://www.kaggle.com/datasets/robikscube/hourly-energy-consumption) — download `PJME_hourly.csv` into the notebook directory or attach the dataset in Kaggle. The raw dataset is not redistributed.

## Workflow

- Chronological sorting and duplicate timestamp removal; regularization to hourly frequency
- Forward-filled history for lag/rolling features only; missing targets excluded
- Calendar features, 1/24/168-hour lags, 24/168-hour rolling averages with a one-hour shift
- Chronological 80/20 split: 116,155 train / 29,039 test observations
- Three naive benchmarks and XGBoost regression
- Feature importance and actual-vs-predicted plots
- Refit on all eligible observations and two-hour recursive forecasting

## Test results

| Model | MAE (MW) | RMSE (MW) | MAPE |
|---|---:|---:|---:|
| XGBoost | 382.59 | 508.09 | 1.22% |
| Naive (1h) | 1070.15 | 1373.97 | 3.48% |
| Daily Naive (24h) | 2184.27 | 3009.09 | 6.93% |
| Weekly Naive (168h) | 3392.14 | 4670.64 | 10.56% |

Relative MAPE reduction vs. best baseline: approximately 65%. Evaluation assumes observed history is available at each one-hour step. Recursive multi-hour performance has not been independently established. Example forecasts after the dataset: 32,524.76 MW (2018-08-03 01:00) and 30,894.44 MW (02:00).

## Run

Install dependencies with `pip install -r requirements.txt`, open the notebook and run sequentially. The notebook includes model export to JSON. Saved notebook outputs document the original training run. Local timestamps are regularized without explicit daylight-saving modeling.

## Author

Murat Çetin — Applied AI & Data Science portfolio.
