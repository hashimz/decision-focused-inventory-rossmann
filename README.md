# decision-focused-inventory-rossmann
Does the decision-focused inventory finding hold on a second retailer? Store-level Rossmann sales

# Decision-Focused Inventory Forecasting on Rossmann Store Sales

Second project in a series on data-driven retail decisions. Project A ([decision-focused-inventory-forecasting](https://github.com/hashimz/decision-focused-inventory-forecasting)) found that quantile forecasts matched to the ordering decision earned much more profit than a median forecast on noisy product-level demand. This project asks whether that finding holds on a second retailer, where demand is much smoother.

## Question

Does ordering at the decision-matched quantile (newsvendor) beat a median forecast and simple baselines on store-level weekly turnover, and how much of any gain comes from promotion and holiday information rather than from the quantile objective?

## Data

Rossmann Store Sales: daily turnover for 1,115 stores, 2013-01-01 to 2015-07-31 (originally a Kaggle competition). The data files are not included in this repository. The notebook downloads `train.csv` and `store.csv` from a copy in the public repository juniorcl/rossman-store-sales. That repository's MIT license covers its code. I have not read the original competition's data terms, so please check them before redistributing the data.

"Demand" here is store turnover (currency), not units. There is no price column, so pricing is not studied here.

Cleaning (all applied to the whole period, using trading history and not sales levels):
- Kept the 935 stores with a complete daily history (180 stores are missing 2014-07-01 to 2014-12-31).
- Built complete Monday-to-Sunday weeks (2013-01-07 to 2015-07-26 as the range in the notebook).
- Dropped 65 stores with any week with no open days, then 15 stores with a zero-sales week or a week with 1-3 open days. 855 stores remain, 133 weeks each (113,715 store-weeks).

## Method

- Features: sales lags (1, 2, 3, 4, 8 weeks), rolling means of past sales (4 and 8 weeks, shifted so the target week is excluded), weekly promo flag, state and school holiday counts, week of year, month, store type, assortment, competition distance and Promo2. `Customers` (recorded the same day as sales) and the target week's open days are not used.
- Models: LightGBM trained for the median and the 0.7, 0.8, 0.9 and 0.95 quantiles, retrained before each window.
- Decisions: newsvendor ordering. Selling value 1 per unit of turnover, unit cost equal to the cost ratio, unsold stock worth nothing, unmet demand lost. The ordering quantile is 1 minus the cost ratio.
- Evaluation: rolling backtest, 4 windows of 13 weeks (2014-07-28 to 2015-07-20). Profit is computed per window as a percentage of perfect-information profit, then averaged over the 4 windows.

## Results

Average profit as % of perfect-information profit:

| Policy | cost 0.05 | 0.10 | 0.20 | 0.30 | 0.50 |
|---|---|---|---|---|---|
| Naive (last week) | 86.0 | 85.2 | 83.3 | 81.0 | 73.4 |
| Moving average (4 weeks) | 90.9 | 90.4 | 89.2 | 87.7 | 82.8 |
| Empirical quantile (last 5 weeks) | 97.2 | 95.9 | 93.2 | 89.9 | 79.8 |
| LightGBM median forecast | 97.1 | 96.9 | 96.5 | 95.9 | 94.1 |
| LightGBM quantile forecast | 99.1 | 98.4 | 97.3 | 96.2 | 94.1 |

Findings:
- The LightGBM quantile policy has the highest average profit at every cost ratio (tied with the median at 0.5, where they are the same model).
- The gain from the quantile objective over the median is small here: 1.9 points at cost 0.05, 0.8 at 0.2, 0.3 at 0.3. In Project A the same comparison was far larger. A possible explanation, which I have not tested, is that store-level turnover is much smoother than product-level demand, leaving less room for improvement.
- Promotion and holiday information matter. Removing the promo flag and holiday counts lowers the quantile policy from 99.1 to 97.8 at cost 0.05 and from 96.2 to 93.2 at cost 0.3. Without them the LightGBM quantile policy beats the empirical-quantile baseline by only 0.6 points at cost 0.05.
- Bootstrap over stores (500 resamples): 95% intervals for the differences above exclude zero, for example LightGBM quantile minus empirical quantile is 1.84 points (1.81 to 1.88) at cost 0.05. These intervals reflect store sampling only.

## Limitations

- Turnover is a stand-in for demand. The cost ratios are assumptions, with no holding costs, lead times or order-size limits.
- One retailer, 2013 to 2015, and a test span of one year. The four windows share training data, so they are not independent experiments. The bootstrap does not capture variation across time.
- The LightGBM quantile forecasts under-cover at high targets (92.1% at the 0.95 target, 86.8% at 0.9, 76.8% at 0.8, averaged over the four windows). No tuning, one random seed.
- Promotions were not randomised. The promo flag helps forecasting, but the results say nothing about the causal effect of promotions.
- Store filters used the whole period and favour stores with regular trading, so the results may not describe stores that close often.
- Profit percentages may be averaged slightly differently from Project A, so the tables are not strictly like-for-like.

## Reproduce

Open `notebooks/01_rossmann_decision_focused_inventory.ipynb` in Google Colab and choose Runtime, then Run all. No GPU is needed.

## License

MIT License (see the LICENSE file).
