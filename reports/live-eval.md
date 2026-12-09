# Live evaluation — predictions vs actuals

Generated 2026-12-09T03:43:14+00:00. Window: flights departed in the last 7 days; per flight, the last prediction written before its actual departure. Matured predictions: **2940**.

Dates 2026-12-02..2026-12-09; observed P(delay > 15) = 0.1895; median lead time between last score and departure = 414.8 min.

| predictor | AUC | Brier | log loss | MAE (min) |
|---|---|---|---|---|
| model | 0.6398 | 0.1501 | 0.4743 | 13.869 |
| baseline_airline_hour | 0.614 | 0.1553 | 0.4892 | 16.296 |
| naive_rate | 0.5 | 0.1536 | 0.4854 | 12.651 |

Coverage: **2940 of 3118** departures in the window (94.3%) carry a prediction written before they left; the rest were never scored in time and are excluded. They are not a random sample — a flight the cron misses is usually one that departed shortly after being scheduled — so the observed late rate above is the rate among *scored* flights, a little higher than the airport's.

## Model minus airline × hour baseline

Paired bootstrap, 2,000 resamples over the 2940 matured flights.

| metric | delta | 95 % CI | separable from noise? |
|---|---:|---|---|
| auc | +0.0258 | [+0.0019, +0.0508] | **yes** |
| brier | -0.0052 | [-0.0083, -0.0018] | **yes** |
| logloss | -0.0149 | [-0.0237, -0.0053] | **yes** |
| mae | -2.43 | [-2.6752, -2.1912] | **yes** |

The model is separably better on: auc, brier, logloss, mae. A metric whose CI straddles 0 is a margin this window cannot distinguish from luck — it is reported, not claimed.

## Per day

| date | n | delayed > 15 | model AUC | baseline AUC | model Brier | model MAE | baseline MAE |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-12-02 † | 237 | 0.1561 | 0.5814 | 0.5939 | 0.1327 | 18.3 | 21.7 |
| 2026-12-03 | 428 | 0.2220 | 0.6700 | 0.6478 | 0.1590 | 16.0 | 17.0 |
| 2026-12-04 | 439 | 0.1663 | 0.6591 | 0.6186 | 0.1445 | 13.9 | 15.7 |
| 2026-12-05 | 435 | 0.1241 | 0.6881 | 0.6751 | 0.1157 | 10.6 | 13.8 |
| 2026-12-06 | 447 | 0.1588 | 0.6681 | 0.6272 | 0.1260 | 11.6 | 15.2 |
| 2026-12-07 | 434 | 0.1935 | 0.6271 | 0.5844 | 0.1494 | 13.8 | 17.6 |
| 2026-12-08 | 422 | 0.2441 | 0.5956 | 0.6067 | 0.1915 | 15.8 | 16.8 |
| 2026-12-09 *† | 98 | 0.4082 | 0.7638 | 0.8022 | 0.2673 | 10.8 | 11.2 |

`*` = thin day (< 100 flights — AUC standard error is large, treat as noise). `†` = partial day (the rolling window starts and ends part-way through a day).

## By forecast horizon (minutes between the last score and the **scheduled** departure)

| horizon | n | delayed > 15 | model AUC | baseline AUC | model MAE |
|---|---:|---:|---:|---:|---:|
| after STD * | 34 | 0.6765 | 0.4506 | 0.2648 | 53.7 |
| < 30 min | 126 | 0.1429 | 0.6322 | 0.5720 | 8.5 |
| 30–120 min | 388 | 0.1959 | 0.6419 | 0.5754 | 12.6 |
| 2–12 h | 1705 | 0.1918 | 0.6506 | 0.6371 | 12.7 |
| > 12 h | 687 | 0.1645 | 0.6373 | 0.6230 | 16.5 |

`*` = thin bucket (< 100 flights — AUC standard error is large, treat as noise). The horizon is measured against the *timetable*, not the actual departure: `actual_ts - scored_at` would be a function of the delay itself (a flight is only ever scored 6 h before it leaves because it left 6 h late), so bucketing on it would stratify by the outcome. `after STD` = the last score was written after the scheduled time, i.e. the flight was already visibly running late.

## Calibration on live data (10 equal-width probability bins)

| bin | n | pred_mean | obs_rate |
|---|---:|---:|---:|
| 0.0-0.1 | 440 | 0.071 | 0.100 |
| 0.1-0.2 | 912 | 0.149 | 0.137 |
| 0.2-0.3 | 831 | 0.248 | 0.190 |
| 0.3-0.4 | 486 | 0.344 | 0.272 |
| 0.4-0.5 | 210 | 0.442 | 0.324 |
| 0.5-0.6 | 48 | 0.534 | 0.438 |
| 0.6-0.7 * | 9 | 0.639 | 0.778 |
| 0.7-0.8 * | 3 | 0.770 | 0.333 |
| 0.8-0.9 * | 1 | 0.848 | 1.000 |

`*` = fewer than 30 flights in the bin: the observed rate moves by 1/n per flight, so these points wander a long way on their own.

## Most confident correct calls

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| RA 410 | 2026-12-08 | RNA | KTM | 0.85 | 51.9 | 136 min |
| VJ 877 | 2026-12-08 | VJC | SGN | 0.74 | 35.7 | 74 min |
| LX 139 | 2026-12-06 | SWR | ZRH | 0.69 | 25.2 | 23 min |
| LX 139 | 2026-12-03 | SWR | ZRH | 0.67 | 27.6 | 44 min |
| LX 139 | 2026-12-07 | SWR | ZRH | 0.65 | 20.6 | 23 min |

That table is picked *after* the fact — it can only ever contain wins. The honest counterpart: of **all 4 calls published at P ≥ 70%**, 2 were actually more than 15 minutes late (50%).

## Biggest misses

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| UO 618 | 2026-12-07 | HKE | ICN | 0.02 | -5.7 | 21 min |
| UO 704 | 2026-12-07 | HKE | BKK | 0.03 | -0.2 | 20 min |
| HU 706 | 2026-12-05 | CHH | HAK | 0.04 | -4.7 | 19 min |
| OD 606 | 2026-12-08 | MXD | KUL | 0.79 | 51.6 | 15 min |
| LX 139 | 2026-12-08 | SWR | ZRH | 0.78 | 27.3 | 10 min |

## By model version

| model_version | n | AUC | Brier | log loss | MAE (min) | first scored | last scored |
|---|---:|---:|---:|---:|---:|---|---|
| e2c2178@2026-11-22T11:25:36+00:00 | 2940 | 0.6398 | 0.1501 | 0.4743 | 13.9 | 2026-12-01T00:48:37+00:00 | 2026-12-08T16:04:37+00:00 |

Live confirmation that a newer model version is actually better takes weeks to accrue at this cron cadence — a version with few matured predictions here is not yet evidence either way.

Model versions in window: {'e2c2178@2026-11-22T11:25:36+00:00': 2940}
