# Paired Seed Statistics (Seeds 1–10: `fixed` vs `adaptive`)

Combined from `results/all_runs.csv` (seeds 1–5) and `results/seeds_6_10/all_runs.csv` (seeds 6–10).  
Bootstrap 95% CI uses **10,000 resamples** (`rng_seed=2026`).  
Positive `% improvement` means `adaptive` is **better** than `fixed`.

| Scenario | Metric | Mean Fixed | Mean Adaptive | Mean Paired % Imp | 95% Bootstrap CI | CI Includes 0? | Wilcoxon `p` | Wins |
| --- | --- | ---: | ---: | ---: | :---: | :---: | ---: | :---: |
| `normal` | `avg_waiting_time` | 32.61 | 35.21 | -10.19% | [-25.23%, +3.18%] | **YES** | 0.43164 | 5/10 |
| `normal` | `p95_waiting_time` | 96.16 | 98.25 | -5.17% | [-17.45%, +7.51%] | **YES** | 0.84570 | 4/10 |
| `normal` | `avg_travel_time` | 88.85 | 92.77 | -5.07% | [-13.75%, +2.75%] | **YES** | 0.43164 | 5/10 |
| `normal` | `avg_queue_length` | 13.97 | 15.06 | -9.71% | [-23.84%, +3.41%] | **YES** | 0.43164 | 5/10 |
| `normal` | `max_queue_length` | 33.80 | 35.00 | -4.21% | [-15.31%, +6.66%] | **YES** | 0.74219 | 4/10 |
| `normal` | `throughput` | 758.50 | 758.90 | +0.06% | [-0.59%, +0.76%] | **YES** | 0.90625 | 3/10 |
| `heavy` | `avg_waiting_time` | 81.57 | 82.08 | -1.11% | [-6.37%, +3.91%] | **YES** | 0.92188 | 5/10 |
| `heavy` | `p95_waiting_time` | 254.53 | 267.14 | -5.63% | [-12.02%, +0.07%] | **YES** | 0.13086 | 3/10 |
| `heavy` | `avg_travel_time` | 164.55 | 162.56 | +0.93% | [-2.59%, +4.48%] | **YES** | 0.62500 | 5/10 |
| `heavy` | `avg_queue_length` | 41.20 | 41.63 | -1.40% | [-5.73%, +2.84%] | **YES** | 0.55664 | 5/10 |
| `heavy` | `max_queue_length` | 67.70 | 80.00 | -18.82% | [-25.94%, -11.54%] | no | 0.00391 | 0/10 |
| `heavy` | `throughput` | 832.10 | 824.80 | -0.88% | [-2.15%, +0.65%] | **YES** | 0.26562 | 2/10 |
| `unequal` | `avg_waiting_time` | 75.17 | 47.48 | +36.89% | [+31.79%, +41.72%] | no | 0.00195 | 10/10 |
| `unequal` | `p95_waiting_time` | 265.33 | 159.25 | +37.81% | [+25.42%, +48.35%] | no | 0.00391 | 9/10 |
| `unequal` | `avg_travel_time` | 156.79 | 116.96 | +25.39% | [+22.83%, +27.98%] | no | 0.00195 | 10/10 |
| `unequal` | `avg_queue_length` | 28.72 | 20.78 | +27.74% | [+22.94%, +32.30%] | no | 0.00195 | 10/10 |
| `unequal` | `max_queue_length` | 48.60 | 47.40 | +2.44% | [-3.71%, +8.79%] | **YES** | 0.51562 | 5/10 |
| `unequal` | `throughput` | 624.00 | 747.40 | +19.82% | [+17.13%, +22.56%] | no | 0.00195 | 10/10 |
| `surge` | `avg_waiting_time` | 51.18 | 52.01 | -1.92% | [-9.12%, +5.34%] | **YES** | 0.76953 | 4/10 |
| `surge` | `p95_waiting_time` | 222.08 | 190.81 | +13.27% | [+6.89%, +19.54%] | no | 0.00391 | 9/10 |
| `surge` | `avg_travel_time` | 119.10 | 120.09 | -0.97% | [-5.54%, +3.46%] | **YES** | 0.92188 | 5/10 |
| `surge` | `avg_queue_length` | 20.83 | 21.22 | -2.06% | [-8.03%, +3.67%] | **YES** | 0.55664 | 4/10 |
| `surge` | `max_queue_length` | 50.60 | 61.90 | -22.27% | [-25.48%, -18.59%] | no | 0.00195 | 0/10 |
| `surge` | `throughput` | 674.30 | 714.40 | +5.97% | [+4.46%, +7.58%] | no | 0.00195 | 10/10 |

## Honest Interpretation

- Any row marked **YES** under `CI Includes 0?` is **not statistically distinguishable from zero** at the 95% level with `n = 10` paired seeds.
- Uncorrected Wilcoxon `p`-values are shown alongside bootstrap CIs for transparency (no multiple-comparison correction applied).
