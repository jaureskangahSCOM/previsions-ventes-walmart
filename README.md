# Sales Forecasting and Safety Stock (Walmart)

Comparison of four forecasting methods on a store's weekly sales, validation over several test windows, then a safety stock calculated from the errors of the best method.

## Data

Dataset: *Walmart Recruiting – Store Sales Forecasting* (Kaggle).

The `train.csv` file is not included in this repository. To get it:
1. Accept the competition rules on Kaggle.
2. Download the data.
3. Place `train.csv` in the `data/` folder.

**[View the full notebook with results on nbviewer](https://nbviewer.org/github/jaureskangahSCOM/previsions-ventes-walmart/blob/main/notebooks/analyse_previsions.ipynb)**

## Contents

- `notebooks/analyse_previsions.ipynb`: full step-by-step analysis, with explanations.
- `requirements.txt`: Python dependencies.

## Methods compared

- Naïve (last value)
- Moving average (4 weeks)
- Simple exponential smoothing
- Holt-Winters (trend and annual seasonality)

Metrics: MAE, MAPE, bias, over three 12-week windows.

## Main results (store 1)

Holt-Winters has the lowest mean MAE (about $52k) across the three windows. The safety stock at a 95% service level with a two-week lead time is about $164k, roughly 10% of average weekly sales.

## Limits

- Only three test windows: the ranking is indicative.
- Errors come from 12-week forecasts, not one-week forecasts.
- Calculation is in sales value, not units.
- Normality of the errors is not tested.
- Holidays are not included in the model.

## Installation

```
pip install -r requirements.txt
jupyter notebook notebooks/analyse_previsions.ipynb
```
