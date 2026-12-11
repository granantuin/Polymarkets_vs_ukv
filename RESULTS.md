# Results: UKV D1 vs Polymarket VWAP — EGLC

## Selection rule
1. Sort the four original VWAP values in descending order.
2. Include `winner_VWAP` if it is **greater than or equal to at least one** of the four original values (equivalent to being greater than or equal to the minimum).
3. If included, it replaces the original lowest VWAP.
4. If it is lower than all four original values, retain the four original VWAP values.
5. Calculate the weighted temperature as `sum(VWAP × temperature) / sum(VWAP)`.
6. If fewer than four valid original VWAP values are available, retain the available values without adding the winner.

## Overall results
Paired observations: **600**.

| Model | MAE (°C) | RMSE (°C) | Bias (°C) | Absolute error ≤ 1 °C |
|---|---:|---:|---:|---:|
| UKV D1 | 0.892 | 1.126 | -0.127 | 63.2% |
| Polymarket VWAP | 0.932 | 1.109 | -0.057 | 56.0% |

Relative MAE difference (VWAP vs UKV): **-4.5%** (positive values indicate a lower VWAP MAE).
Relative RMSE difference: **+1.5%** (positive values indicate a lower VWAP RMSE).

## Results by cycle
| Cycle | Model | N | MAE (°C) | RMSE (°C) | Bias (°C) | ≤ 1 °C |
|---|---|---:|---:|---:|---:|---:|
| 06Z | UKV D1 | 198 | 0.962 | 1.199 | -0.214 | 59.6% |
| 06Z | Polymarket VWAP | 198 | 0.984 | 1.155 | -0.051 | 51.0% |
| 12Z | UKV D1 | 200 | 0.888 | 1.112 | -0.131 | 64.0% |
| 12Z | Polymarket VWAP | 200 | 0.936 | 1.108 | -0.075 | 57.5% |
| 18Z | UKV D1 | 202 | 0.827 | 1.064 | -0.036 | 65.8% |
| 18Z | Polymarket VWAP | 202 | 0.879 | 1.062 | -0.044 | 59.4% |

## Dataset summary
- Total rows: 612; paired observations: 600.
- `winner_VWAP` included: 142/612.
- Period: 2026-03-13 to 2026-10-12.
