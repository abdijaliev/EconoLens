# Changelog

## 0.2.0 — December 2026

- Data extended to November 2026 (October and November 2026 stat.uz releases added; 16 releases in total).
- Official weights now estimated from the latest release of the year (November 2026) instead of September: larger changes since December mean smaller rounding error. Headline check: 7.03% vs 7.0% published.
- Example baskets, 12 months to November 2026: official 7.03%, student 6.82%, family 7.17%, pensioner 7.68%.
- First out-of-sample forecast check: October forecast +0.52%, actual +0.62%.

## 0.1.0 — October 2026

- MVP web app: basket builder, personal inflation, salary and purchasing power, forecast, scenarios, RU/UZ/EN explanations.
- Official CPI data by 13 divisions, Aug 2024 – Sep 2026, rebuilt from 14 stat.uz releases with automatic consistency checks.
- Estimated official basket weights for 2026.
- Forecast with walk-forward backtest against naive baselines.
- Unit tests and GitHub Actions workflow.

## Forecast log

Compare each forecast with the actual release when it comes out.

| Made in | For month | Forecast (official basket, m/m) | Actual | Error |
|---|---|---|---|---|
| Oct 2026 | Oct 2026 | +0.52% (95%: 0.00% .. +1.04%) | +0.62% | −0.10 p.p. (inside band) |
| Dec 2026 | Dec 2026 | +0.58% (95%: −0.09% .. +1.24%) | | |
