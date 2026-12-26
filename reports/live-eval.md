# Live evaluation — predictions vs actuals

Generated 2026-12-26T21:45:57+00:00. Window: flights departed in the last 7 days; per flight, the last prediction written before its actual departure. Matured predictions: **3282**.

Dates 2026-12-20..2026-12-27; observed P(delay > 15) = 0.2127; median lead time between last score and departure = 182.5 min.

| predictor | AUC | Brier | log loss | MAE (min) |
|---|---|---|---|---|
| model | 0.626 | 0.1654 | 0.5119 | 14.837 |
| baseline_airline_hour | 0.6066 | 0.1674 | 0.5417 | 15.741 |
| naive_rate | 0.5 | 0.1674 | 0.5175 | 13.389 |

Coverage: **3282 of 3327** departures in the window (98.7%) carry a prediction written before they left; the rest were never scored in time and are excluded. They are not a random sample — a flight the cron misses is usually one that departed shortly after being scheduled — so the observed late rate above is the rate among *scored* flights, a little higher than the airport's.

## Model minus airline × hour baseline

Paired bootstrap, 2,000 resamples over the 3282 matured flights.

| metric | delta | 95 % CI | separable from noise? |
|---|---:|---|---|
| auc | +0.0194 | [-0.0003, +0.0380] | no — CI straddles 0 |
| brier | -0.0020 | [-0.0052, +0.0012] | no — CI straddles 0 |
| logloss | -0.0298 | [-0.0533, -0.0087] | **yes** |
| mae | -0.90 | [-1.1214, -0.6948] | **yes** |

The model is separably better on: logloss, mae. A metric whose CI straddles 0 is a margin this window cannot distinguish from luck — it is reported, not claimed.

## Per day

| date | n | delayed > 15 | model AUC | baseline AUC | model Brier | model MAE | baseline MAE |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-12-20 † | 419 | 0.2673 | 0.6104 | 0.6161 | 0.1935 | 16.4 | 16.3 |
| 2026-12-21 | 472 | 0.2521 | 0.6327 | 0.5875 | 0.1794 | 16.4 | 17.4 |
| 2026-12-22 | 465 | 0.2602 | 0.6692 | 0.6748 | 0.1795 | 16.3 | 16.4 |
| 2026-12-23 | 468 | 0.1346 | 0.6958 | 0.6490 | 0.1177 | 11.7 | 14.2 |
| 2026-12-24 | 467 | 0.1927 | 0.6126 | 0.6408 | 0.1660 | 15.7 | 14.5 |
| 2026-12-25 | 477 | 0.1468 | 0.6015 | 0.5519 | 0.1388 | 13.2 | 15.3 |
| 2026-12-26 | 471 | 0.2208 | 0.5956 | 0.5799 | 0.1695 | 14.4 | 16.3 |
| 2026-12-27 *† | 43 | 0.4419 | 0.4101 | 0.3739 | 0.3463 | 15.4 | 14.4 |

`*` = thin day (< 100 flights — AUC standard error is large, treat as noise). `†` = partial day (the rolling window starts and ends part-way through a day).

## By forecast horizon (minutes between the last score and the **scheduled** departure)

| horizon | n | delayed > 15 | model AUC | baseline AUC | model MAE |
|---|---:|---:|---:|---:|---:|
| after STD | 102 | 0.6667 | 0.6008 | 0.5329 | 45.8 |
| < 30 min | 273 | 0.1758 | 0.5881 | 0.6005 | 14.9 |
| 30–120 min | 850 | 0.2318 | 0.6353 | 0.5726 | 13.9 |
| 2–12 h | 2022 | 0.1899 | 0.6448 | 0.6365 | 13.7 |
| > 12 h * | 35 | 0.0286 | 0.4706 | 0.4706 | 9.8 |

`*` = thin bucket (< 100 flights — AUC standard error is large, treat as noise). The horizon is measured against the *timetable*, not the actual departure: `actual_ts - scored_at` would be a function of the delay itself (a flight is only ever scored 6 h before it leaves because it left 6 h late), so bucketing on it would stratify by the outcome. `after STD` = the last score was written after the scheduled time, i.e. the flight was already visibly running late.

## Calibration on live data (10 equal-width probability bins)

| bin | n | pred_mean | obs_rate |
|---|---:|---:|---:|
| 0.0-0.1 | 349 | 0.070 | 0.129 |
| 0.1-0.2 | 809 | 0.151 | 0.159 |
| 0.2-0.3 | 935 | 0.249 | 0.181 |
| 0.3-0.4 | 712 | 0.347 | 0.254 |
| 0.4-0.5 | 307 | 0.440 | 0.287 |
| 0.5-0.6 | 106 | 0.543 | 0.396 |
| 0.6-0.7 | 51 | 0.651 | 0.667 |
| 0.7-0.8 * | 12 | 0.723 | 0.750 |
| 0.9-1.0 * | 1 | 0.911 | 1.000 |

`*` = fewer than 30 flights in the bin: the observed rate moves by 1/n per flight, so these points wander a long way on their own.

## Most confident correct calls

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| RA 410 | 2026-12-22 | RNA | KTM | 0.91 | 72.7 | 98 min |
| LX 139 | 2026-12-21 | SWR | ZRH | 0.74 | 31.3 | 21 min |
| JX 236 | 2026-12-20 | SJX | TPE | 0.73 | 40.3 | 56 min |
| BR 872 | 2026-12-20 | EVA | TPE | 0.73 | 39.3 | 77 min |
| VJ 985 | 2026-12-26 | VJC | PQC | 0.72 | 33.2 | 124 min |

That table is picked *after* the fact — it can only ever contain wins. The honest counterpart: of **all 13 calls published at P ≥ 70%**, 10 were actually more than 15 minutes late (77%).

## Biggest misses

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| QR 815 | 2026-12-24 | QTR | DOH | 0.04 | 5.2 | 26 min |
| UO 854 | 2026-12-27 | HKE | NRT | 0.04 | -4.2 | 22 min |
| MU 726 | 2026-12-25 | CES | PVG | 0.04 | 0.4 | 304 min |
| JX 236 | 2026-12-24 | SJX | TPE | 0.76 | 42.3 | 6 min |
| JX 236 | 2026-12-26 | SJX | TPE | 0.73 | 35.8 | -1 min |

## By model version

| model_version | n | AUC | Brier | log loss | MAE (min) | first scored | last scored |
|---|---:|---:|---:|---:|---:|---|---|
| be592e0@2026-12-13T17:42:08+00:00 | 3282 | 0.6260 | 0.1654 | 0.5119 | 14.8 | 2026-12-19T21:49:34+00:00 | 2026-12-26T16:42:46+00:00 |

Live confirmation that a newer model version is actually better takes weeks to accrue at this cron cadence — a version with few matured predictions here is not yet evidence either way.

Model versions in window: {'be592e0@2026-12-13T17:42:08+00:00': 3282}
