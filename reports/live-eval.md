# Live evaluation — predictions vs actuals

Generated 2026-11-28T23:39:21+00:00. Window: flights departed in the last 7 days; per flight, the last prediction written before its actual departure. Matured predictions: **2932**.

Dates 2026-11-22..2026-11-29; observed P(delay > 15) = 0.1681; median lead time between last score and departure = 229.6 min.

| predictor | AUC | Brier | log loss | MAE (min) |
|---|---|---|---|---|
| model | 0.65 | 0.1362 | 0.4378 | 11.96 |
| baseline_airline_hour | 0.6167 | 0.1476 | 0.4701 | 14.689 |
| naive_rate | 0.5 | 0.1399 | 0.4529 | 10.822 |

Coverage: **2932 of 2973** departures in the window (98.6%) carry a prediction written before they left; the rest were never scored in time and are excluded. They are not a random sample — a flight the cron misses is usually one that departed shortly after being scheduled — so the observed late rate above is the rate among *scored* flights, a little higher than the airport's.

## Model minus airline × hour baseline

Paired bootstrap, 2,000 resamples over the 2932 matured flights.

| metric | delta | 95 % CI | separable from noise? |
|---|---:|---|---|
| auc | +0.0333 | [+0.0081, +0.0590] | **yes** |
| brier | -0.0114 | [-0.0145, -0.0083] | **yes** |
| logloss | -0.0323 | [-0.0413, -0.0237] | **yes** |
| mae | -2.73 | [-2.9994, -2.4621] | **yes** |

The model is separably better on: auc, brier, logloss, mae. A metric whose CI straddles 0 is a margin this window cannot distinguish from luck — it is reported, not claimed.

## Per day

| date | n | delayed > 15 | model AUC | baseline AUC | model Brier | model MAE | baseline MAE |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-11-22 † | 386 | 0.1399 | 0.6580 | 0.5762 | 0.1169 | 10.8 | 15.3 |
| 2026-11-23 | 425 | 0.1412 | 0.6263 | 0.6116 | 0.1223 | 11.1 | 15.6 |
| 2026-11-24 | 404 | 0.1634 | 0.6589 | 0.5917 | 0.1365 | 12.9 | 15.2 |
| 2026-11-25 | 411 | 0.1411 | 0.7359 | 0.6809 | 0.1116 | 9.6 | 13.4 |
| 2026-11-26 | 410 | 0.2220 | 0.5964 | 0.6257 | 0.1740 | 15.8 | 15.6 |
| 2026-11-27 | 432 | 0.2060 | 0.6630 | 0.6596 | 0.1534 | 12.5 | 14.5 |
| 2026-11-28 | 428 | 0.1519 | 0.6248 | 0.5785 | 0.1323 | 11.1 | 13.7 |
| 2026-11-29 *† | 36 | 0.2778 | 0.6923 | 0.7558 | 0.1981 | 9.3 | 10.6 |

`*` = thin day (< 100 flights — AUC standard error is large, treat as noise). `†` = partial day (the rolling window starts and ends part-way through a day).

## By forecast horizon (minutes between the last score and the **scheduled** departure)

| horizon | n | delayed > 15 | model AUC | baseline AUC | model MAE |
|---|---:|---:|---:|---:|---:|
| after STD * | 46 | 0.7174 | 0.5967 | 0.5606 | 46.2 |
| < 30 min | 190 | 0.1737 | 0.6919 | 0.6466 | 11.3 |
| 30–120 min | 612 | 0.1699 | 0.6420 | 0.5944 | 10.6 |
| 2–12 h | 1989 | 0.1564 | 0.6444 | 0.6221 | 11.8 |
| > 12 h * | 95 | 0.1263 | 0.8464 | 0.7299 | 8.5 |

`*` = thin bucket (< 100 flights — AUC standard error is large, treat as noise). The horizon is measured against the *timetable*, not the actual departure: `actual_ts - scored_at` would be a function of the delay itself (a flight is only ever scored 6 h before it leaves because it left 6 h late), so bucketing on it would stratify by the outcome. `after STD` = the last score was written after the scheduled time, i.e. the flight was already visibly running late.

## Calibration on live data (10 equal-width probability bins)

| bin | n | pred_mean | obs_rate |
|---|---:|---:|---:|
| 0.0-0.1 | 577 | 0.068 | 0.076 |
| 0.1-0.2 | 999 | 0.151 | 0.136 |
| 0.2-0.3 | 808 | 0.245 | 0.199 |
| 0.3-0.4 | 376 | 0.343 | 0.229 |
| 0.4-0.5 | 114 | 0.434 | 0.342 |
| 0.5-0.6 | 33 | 0.542 | 0.333 |
| 0.6-0.7 * | 19 | 0.631 | 0.579 |
| 0.7-0.8 * | 4 | 0.731 | 1.000 |
| 0.8-0.9 * | 2 | 0.828 | 0.500 |

`*` = fewer than 30 flights in the bin: the observed rate moves by 1/n per flight, so these points wander a long way on their own.

## Most confident correct calls

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| VJ 985 | 2026-11-26 | VJC | PQC | 0.80 | 44.7 | 101 min |
| QF 128 | 2026-11-26 | QFA | SYD | 0.75 | 32.4 | 26 min |
| K6 681 | 2026-11-27 | KHV | KTI | 0.74 | 32.4 | 27 min |
| VJ 877 | 2026-11-26 | VJC | SGN | 0.73 | 42.6 | 19 min |
| JX 236 | 2026-11-26 | SJX | TPE | 0.70 | 28.3 | 22 min |

That table is picked *after* the fact — it can only ever contain wins. The honest counterpart: of **all 6 calls published at P ≥ 70%**, 5 were actually more than 15 minutes late (83%).

## Biggest misses

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| CA 794 | 2026-11-23 | CCA | HGH | 0.04 | 3.9 | 27 min |
| EK 383 | 2026-11-28 | UAE | DXB | 0.04 | 2.4 | 24 min |
| GA 873 | 2026-11-25 | GIA | CGK | 0.04 | 3.7 | 18 min |
| RA 410 | 2026-11-25 | RNA | KTM | 0.85 | 50.9 | -7 min |
| LX 139 | 2026-11-26 | SWR | ZRH | 0.67 | 27.2 | 14 min |

## By model version

| model_version | n | AUC | Brier | log loss | MAE (min) | first scored | last scored |
|---|---:|---:|---:|---:|---:|---|---|
| e2c2178@2026-11-22T11:25:36+00:00 | 2506 | 0.6456 | 0.1406 | 0.4483 | 12.2 | 2026-11-22T17:57:19+00:00 | 2026-11-28T17:02:22+00:00 |
| f6ae66c@2026-11-01T10:28:21+00:00 | 426 | 0.6715 | 0.1107 | 0.3764 | 10.3 | 2026-11-21T10:24:33+00:00 | 2026-11-22T10:28:12+00:00 |

Live confirmation that a newer model version is actually better takes weeks to accrue at this cron cadence — a version with few matured predictions here is not yet evidence either way.

Model versions in window: {'e2c2178@2026-11-22T11:25:36+00:00': 2506, 'f6ae66c@2026-11-01T10:28:21+00:00': 426}
