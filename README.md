# Rusty Bargain: Used Car Price Prediction

## Problem
Predict the market value of a used car for an app, balancing prediction quality (RMSE), prediction speed and training time.

## Data
About 354,000 car listings with technical specifications and listing price (EUR).

## Approach
1. Data cleaning: duplicates, impossible years, prices and power values.
2. Comparison of linear regression, decision tree, Random Forest, CatBoost and LightGBM on a validation set.
3. Final model evaluated once on the test set, with training and prediction times.

## Results

| Metric | Value |
|---|---|
| Model | LightGBM (native categorical features) |
| Test RMSE | 1,486 EUR |
| Baseline RMSE | 4,509 EUR |
| Training time | ~4 s |

## Notebook
[`rusty_bargain_car_price_prediction.ipynb`](rusty_bargain_car_price_prediction.ipynb)

## How to run
The notebook loads its data directly from [ZarRomM/Datasets](https://github.com/ZarRomM/Datasets), so it runs as is:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn lightgbm catboost statsmodels
jupyter notebook rusty_bargain_car_price_prediction.ipynb
```

## Tech stack
Python · pandas · scikit-learn · LightGBM · CatBoost

---
Author: **Mauricio Zárate Romero** · [LinkedIn](https://www.linkedin.com/in/mzarom) · [GitHub](https://github.com/ZarRomM)
