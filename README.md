# CGC Compressor Fouling: Detection, Remaining Useful Life and Maintenance Trigger

ISE 506 (Advanced Reliability Engineering), KFUPM, Term 261 · Group 6

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/muusa1738/CGC-Compressor-Data/blob/main/CGC-Compressor-Analysis.ipynb)

This repository contains the data and the analysis notebook for the course project
*Ensemble Anomaly Detection and Wiener-Process Prognostics for Fouling Degradation in an Industrial
Cracked Gas Compressor*. The notebook reproduces the tables and figures in the report from the raw hourly
historian exports.

## Files

| File | Contents |
|---|---|
| `CGC-Compressor-Analysis.ipynb` | Full analysis, step by step |
| `Trainning Data For CGC Compressor(1).xlsx` | Clean post-overhaul baseline, Mar 2023 – May 2024 (hourly) |
| `Data For CGC Compressor 2025(4).xlsx` | Evaluation data, 2025 (hourly) |
| `Data For CGC Compressor 2026(4).xlsx` | Evaluation data, 1 Jan – 18 Nov 2026 (hourly) |

Each file holds 19 process variables: suction and discharge pressure and temperature of the four stages,
and mass flow at stage 1, stages 2/3 and stage 4.

## How to run

Click **Open in Colab** above, then **Runtime → Run all**. The notebook reads the Excel files straight
from this repository; the full run takes about a minute. To run locally:

```bash
pip install numpy pandas scipy scikit-learn matplotlib openpyxl
jupyter notebook CGC-Compressor-Analysis.ipynb
```

## Method

1. **Data preparation**: remove invalid historian hours and shutdowns (stage 1 flow < 300 t/h).
2. **Chronological split** of the 10,887 clean hours: 70% training, 10% validation, 20% test; variables
   standardized with the training subset only.
3. **Detection layer**: ensembles of 36 Isolation Forest and 18 One-Class SVM configurations; threshold at
   the 2nd percentile of validation scores; configurations accepted if the test false-alarm rate is ≤ 2%.
   The monthly **Health Index** is the share of hours classified as normal, and the **P point** is the
   first of three consecutive months below 90%.
4. **Degradation indicator**: weekly discharge throughput loss
   D(t) = 100 (1 − Q̄₄(t) / Q̄₄,clean), weeks with at least 72 running hours.
5. **Trend models**: linear vs exponential, compared by R² and a 20-week time-ordered hold-out.
6. **Wiener process with drift**: drift uncertainty from an 8-week moving-block bootstrap; diffusion from
   4-week-smoothed residuals.
7. **Monte Carlo RUL**: 20,000 paths to the 25% failure threshold (20% and 30% as sensitivity cases),
   giving RUL percentiles and the reliability function R(t).
8. **Lifetime distribution**: inverse Gaussian vs Weibull, checked with a parametric-bootstrap
   Kolmogorov–Smirnov test (α = 0.05).
9. **Maintenance trigger**: rolling-origin refit every month; maintenance is due when the 10th percentile
   of the RUL falls within the planning horizon H (1 month; 6 months as sensitivity).

## Main results

| Quantity | Value |
|---|---|
| Test false-alarm rate (IF / OCSVM) | 0.9% / 1.1% |
| Median IF Health Index, 2025 → 2026 | 72% → 30% |
| P point (onset of detectable degradation) | May 2025 |
| Drift of throughput loss | 0.50 points per month |
| Current loss D₀ | 10.3% |
| Median RUL to 25% loss (80% interval) | 26.5 months (13.8–52.0) |
| RUL distribution | Inverse Gaussian (Weibull rejected by KS test) |
| Maintenance trigger (H = 1 month) | Not yet fired |

## Requirements

Python 3.9+, numpy, pandas, scipy, scikit-learn, matplotlib, openpyxl.
