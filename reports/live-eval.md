# Live evaluation — predictions vs actuals

Generated 2026-12-05T00:55:02+00:00. Window: flights departed in the last 7 days; per flight, the last prediction written before its actual departure. Matured predictions: **2919**.

Dates 2026-11-28..2026-12-05; observed P(delay > 15) = 0.1631; median lead time between last score and departure = 453.4 min.

| predictor | AUC | Brier | log loss | MAE (min) |
|---|---|---|---|---|
| model | 0.6456 | 0.1343 | 0.4352 | 13.712 |
| baseline_airline_hour | 0.6098 | 0.146 | 0.4681 | 16.582 |
| naive_rate | 0.5 | 0.1365 | 0.4447 | 12.358 |

Coverage: **2919 of 3023** departures in the window (96.6%) carry a prediction written before they left; the rest were never scored in time and are excluded. They are not a random sample — a flight the cron misses is usually one that departed shortly after being scheduled — so the observed late rate above is the rate among *scored* flights, a little higher than the airport's.

## Model minus airline × hour baseline

Paired bootstrap, 2,000 resamples over the 2919 matured flights.

| metric | delta | 95 % CI | separable from noise? |
|---|---:|---|---|
| auc | +0.0358 | [+0.0113, +0.0606] | **yes** |
| brier | -0.0117 | [-0.0145, -0.0086] | **yes** |
| logloss | -0.0329 | [-0.0415, -0.0236] | **yes** |
| mae | -2.87 | [-3.1038, -2.6462] | **yes** |

The model is separably better on: auc, brier, logloss, mae. A metric whose CI straddles 0 is a margin this window cannot distinguish from luck — it is reported, not claimed.

## Per day

| date | n | delayed > 15 | model AUC | baseline AUC | model Brier | model MAE | baseline MAE |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-11-28 † | 337 | 0.1662 | 0.6197 | 0.5634 | 0.1413 | 12.2 | 15.0 |
| 2026-11-29 | 427 | 0.1593 | 0.6114 | 0.5717 | 0.1396 | 14.3 | 17.6 |
| 2026-11-30 | 429 | 0.1515 | 0.6441 | 0.6069 | 0.1257 | 11.3 | 15.5 |
| 2026-12-01 | 421 | 0.1473 | 0.7079 | 0.6317 | 0.1165 | 14.1 | 17.3 |
| 2026-12-02 | 403 | 0.1315 | 0.6332 | 0.6188 | 0.1134 | 14.5 | 18.4 |
| 2026-12-03 | 428 | 0.2220 | 0.6700 | 0.6478 | 0.1590 | 16.0 | 17.0 |
| 2026-12-04 | 439 | 0.1663 | 0.6591 | 0.6186 | 0.1445 | 13.9 | 15.7 |
| 2026-12-05 *† | 35 | 0.1143 | 0.3145 | 0.3266 | 0.1381 | 7.6 | 9.8 |

`*` = thin day (< 100 flights — AUC standard error is large, treat as noise). `†` = partial day (the rolling window starts and ends part-way through a day).

## By forecast horizon (minutes between the last score and the **scheduled** departure)

| horizon | n | delayed > 15 | model AUC | baseline AUC | model MAE |
|---|---:|---:|---:|---:|---:|
| after STD * | 31 | 0.6774 | 0.6476 | 0.5190 | 45.2 |
| < 30 min * | 97 | 0.1340 | 0.6914 | 0.6438 | 9.5 |
| 30–120 min | 347 | 0.1585 | 0.6111 | 0.6058 | 12.2 |
| 2–12 h | 1624 | 0.1595 | 0.6412 | 0.5966 | 12.9 |
| > 12 h | 820 | 0.1561 | 0.6724 | 0.6404 | 15.2 |

`*` = thin bucket (< 100 flights — AUC standard error is large, treat as noise). The horizon is measured against the *timetable*, not the actual departure: `actual_ts - scored_at` would be a function of the delay itself (a flight is only ever scored 6 h before it leaves because it left 6 h late), so bucketing on it would stratify by the outcome. `after STD` = the last score was written after the scheduled time, i.e. the flight was already visibly running late.

## Calibration on live data (10 equal-width probability bins)

| bin | n | pred_mean | obs_rate |
|---|---:|---:|---:|
| 0.0-0.1 | 605 | 0.068 | 0.081 |
| 0.1-0.2 | 912 | 0.150 | 0.124 |
| 0.2-0.3 | 781 | 0.244 | 0.184 |
| 0.3-0.4 | 445 | 0.340 | 0.240 |
| 0.4-0.5 | 146 | 0.434 | 0.336 |
| 0.5-0.6 * | 21 | 0.553 | 0.381 |
| 0.6-0.7 * | 7 | 0.637 | 0.714 |
| 0.7-0.8 * | 1 | 0.742 | 0.000 |
| 0.8-0.9 * | 1 | 0.808 | 1.000 |

`*` = fewer than 30 flights in the bin: the observed rate moves by 1/n per flight, so these points wander a long way on their own.

## Most confident correct calls

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| RA 410 | 2026-12-01 | RNA | KTM | 0.81 | 47.0 | 99 min |
| LX 139 | 2026-11-28 | SWR | ZRH | 0.67 | 24.2 | 34 min |
| LX 139 | 2026-12-03 | SWR | ZRH | 0.67 | 27.6 | 44 min |
| VJ 877 | 2026-11-29 | VJC | SGN | 0.64 | 25.6 | 180 min |
| VJ 877 | 2026-12-03 | VJC | SGN | 0.61 | 36.1 | 25 min |

That table is picked *after* the fact — it can only ever contain wins. The honest counterpart: of **all 2 calls published at P ≥ 70%**, 1 were actually more than 15 minutes late (50%).

## Biggest misses

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| 3U 8396 | 2026-11-30 | CSC | CTU | 0.03 | -4.4 | 30 min |
| CA 118 | 2026-12-01 | CCA | PEK | 0.04 | 2.2 | 25 min |
| UO 622 | 2026-11-30 | HKE | HND | 0.04 | -2.8 | 23 min |
| LX 139 | 2026-11-29 | SWR | ZRH | 0.74 | 30.2 | 15 min |
| LX 139 | 2026-12-04 | SWR | ZRH | 0.63 | 29.1 | 3 min |

## By model version

| model_version | n | AUC | Brier | log loss | MAE (min) | first scored | last scored |
|---|---:|---:|---:|---:|---:|---|---|
| e2c2178@2026-11-22T11:25:36+00:00 | 2919 | 0.6456 | 0.1343 | 0.4352 | 13.7 | 2026-11-27T06:19:16+00:00 | 2026-12-04T09:04:15+00:00 |

Live confirmation that a newer model version is actually better takes weeks to accrue at this cron cadence — a version with few matured predictions here is not yet evidence either way.

Model versions in window: {'e2c2178@2026-11-22T11:25:36+00:00': 2919}
