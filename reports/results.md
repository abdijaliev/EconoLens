# Results (2024-08 .. 2026-11)

## 12-month inflation by basket

| Basket | Inflation | Gap vs official, p.p. | Largest gap driver |
|---|---|---|---|
| official (estimated weights) | 7.03% | - | - |
| student | 6.82% | -0.20 | housing (-0.37) |
| family_with_children | 7.17% | +0.15 | housing (+0.17) |
| pensioner | 7.68% | +0.65 | housing (+0.71) |

## Forecast backtest (official basket, 1 month ahead, last 12 months)

| Method | How it works | MAE, p.p. | RMSE, p.p. |
|---|---|---|---|
| mean_12m | average monthly change over the last 12 months | 0.256 | 0.340 |
| naive | next month = last month | 0.320 | 0.407 |
| seasonal_naive | same month one year ago | 0.334 | 0.511 |

Chosen method: **mean_12m**. Next 3 months: +1.69% (95% band +0.53% .. +2.84%).
