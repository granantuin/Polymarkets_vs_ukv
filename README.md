# EGLC — UKV D1 vs Polymarket VWAP

Comparison of daily maximum temperature at London City Airport (EGLC), using METAR observations as the reference and UKV D1 / Polymarket VWAP estimates for the 06Z, 12Z and 18Z cycles.

## Overall results
- Paired observations: **600**
- UKV D1 MAE: **0.892 °C**
- Polymarket VWAP MAE: **0.932 °C**
- Relative MAE difference (VWAP vs UKV): **-4.5%**
- UKV D1 RMSE: **1.126 °C**
- Polymarket VWAP RMSE: **1.109 °C**

See [`RESULTS.md`](RESULTS.md) for cycle-level results.

## Four-VWAP selection rule
1. Sort the four original VWAP values in descending order.
2. Include `winner_VWAP` only if it is **greater than or equal to at least one** of the four original VWAP values (equivalent to `winner_VWAP >= minimum(VWAP_1...VWAP_4)`).
3. If included, replace the original lowest VWAP with `winner_VWAP`.
4. Otherwise, retain the four original VWAP values.
5. Calculate the weighted temperature as `sum(VWAP × temperature) / sum(VWAP)`.

## Files
| File | Contents |
|---|---|
| `EGLC_full_analysis.xlsx` | Metrics, forecasts, VWAP selection and source sheets |
| `EGLC_global_metrics.csv` | Overall metrics |
| `EGLC_metrics_by_cycle.csv` | Metrics by cycle |
| `EGLC_predictions_and_VWAP_selection.csv` | Forecasts and selected markets |
| `EGLC_errors_by_date_and_cycle.csv` | Errors by observation |
| `EGLC_MAE_UKV_vs_VWAP.png` | MAE comparison chart |
| `RESULTS.md` | Full results report |

## Source
`EGLC_top4_market_labels_UKV_D1_Ti_METAR_con_VWAP_ganador.xlsx`, sheets `top4_market_label_06Z`, `top4_market_label_12Z` and `top4_market_label_18Z`. Check redistribution rights before publishing source data on GitHub.
