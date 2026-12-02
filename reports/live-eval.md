# Live evaluation — predictions vs actuals

Generated 2026-12-02T15:05:41+00:00. Window: flights departed in the last 7 days; per flight, the last prediction written before its actual departure. Matured predictions: **2958**.

Dates 2026-11-25..2026-12-02; observed P(delay > 15) = 0.1663; median lead time between last score and departure = 288.4 min.

| predictor | AUC | Brier | log loss | MAE (min) |
|---|---|---|---|---|
| model | 0.6477 | 0.1358 | 0.4379 | 13.192 |
| baseline_airline_hour | 0.6141 | 0.1471 | 0.4694 | 15.905 |
| naive_rate | 0.5 | 0.1387 | 0.45 | 11.83 |

Coverage: **2958 of 3359** departures in the window (88.1%) carry a prediction written before they left; the rest were never scored in time and are excluded. They are not a random sample — a flight the cron misses is usually one that departed shortly after being scheduled — so the observed late rate above is the rate among *scored* flights, a little higher than the airport's.

## Model minus airline × hour baseline

Paired bootstrap, 2,000 resamples over the 2958 matured flights.

| metric | delta | 95 % CI | separable from noise? |
|---|---:|---|---|
| auc | +0.0336 | [+0.0069, +0.0587] | **yes** |
| brier | -0.0113 | [-0.0144, -0.0081] | **yes** |
| logloss | -0.0315 | [-0.0407, -0.0220] | **yes** |
| mae | -2.71 | [-2.9617, -2.4715] | **yes** |

The model is separably better on: auc, brier, logloss, mae. A metric whose CI straddles 0 is a margin this window cannot distinguish from luck — it is reported, not claimed.

## Per day

| date | n | delayed > 15 | model AUC | baseline AUC | model Brier | model MAE | baseline MAE |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-11-25 *† | 11 | 0.1818 | 0.7222 | 0.2222 | 0.1489 | 18.5 | 22.6 |
| 2026-11-26 | 410 | 0.2220 | 0.5964 | 0.6257 | 0.1740 | 15.8 | 15.6 |
| 2026-11-27 | 432 | 0.2060 | 0.6630 | 0.6596 | 0.1534 | 12.5 | 14.5 |
| 2026-11-28 | 428 | 0.1519 | 0.6248 | 0.5785 | 0.1323 | 11.1 | 13.7 |
| 2026-11-29 | 427 | 0.1593 | 0.6114 | 0.5717 | 0.1396 | 14.3 | 17.6 |
| 2026-11-30 | 429 | 0.1515 | 0.6441 | 0.6069 | 0.1257 | 11.3 | 15.5 |
| 2026-12-01 | 421 | 0.1473 | 0.7079 | 0.6317 | 0.1165 | 14.1 | 17.3 |
| 2026-12-02 † | 400 | 0.1250 | 0.6473 | 0.6275 | 0.1084 | 13.2 | 17.2 |

`*` = thin day (< 100 flights — AUC standard error is large, treat as noise). `†` = partial day (the rolling window starts and ends part-way through a day).

## By forecast horizon (minutes between the last score and the **scheduled** departure)

| horizon | n | delayed > 15 | model AUC | baseline AUC | model MAE |
|---|---:|---:|---:|---:|---:|
| after STD * | 48 | 0.6667 | 0.5781 | 0.5020 | 36.4 |
| < 30 min | 170 | 0.1471 | 0.7319 | 0.6633 | 10.4 |
| 30–120 min | 532 | 0.1598 | 0.6464 | 0.6165 | 10.7 |
| 2–12 h | 1787 | 0.1668 | 0.6387 | 0.6119 | 13.7 |
| > 12 h | 421 | 0.1235 | 0.6580 | 0.6432 | 12.8 |

`*` = thin bucket (< 100 flights — AUC standard error is large, treat as noise). The horizon is measured against the *timetable*, not the actual departure: `actual_ts - scored_at` would be a function of the delay itself (a flight is only ever scored 6 h before it leaves because it left 6 h late), so bucketing on it would stratify by the outcome. `after STD` = the last score was written after the scheduled time, i.e. the flight was already visibly running late.

## Calibration on live data (10 equal-width probability bins)

| bin | n | pred_mean | obs_rate |
|---|---:|---:|---:|
| 0.0-0.1 | 646 | 0.068 | 0.082 |
| 0.1-0.2 | 958 | 0.150 | 0.127 |
| 0.2-0.3 | 782 | 0.244 | 0.201 |
| 0.3-0.4 | 406 | 0.342 | 0.254 |
| 0.4-0.5 | 112 | 0.430 | 0.295 |
| 0.5-0.6 | 31 | 0.551 | 0.323 |
| 0.6-0.7 * | 16 | 0.636 | 0.500 |
| 0.7-0.8 * | 5 | 0.733 | 0.800 |
| 0.8-0.9 * | 2 | 0.804 | 1.000 |

`*` = fewer than 30 flights in the bin: the observed rate moves by 1/n per flight, so these points wander a long way on their own.

## Most confident correct calls

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| RA 410 | 2026-12-01 | RNA | KTM | 0.81 | 47.0 | 99 min |
| VJ 985 | 2026-11-26 | VJC | PQC | 0.80 | 44.7 | 101 min |
| QF 128 | 2026-11-26 | QFA | SYD | 0.75 | 32.4 | 26 min |
| K6 681 | 2026-11-27 | KHV | KTI | 0.74 | 32.4 | 27 min |
| VJ 877 | 2026-11-26 | VJC | SGN | 0.73 | 42.6 | 19 min |

That table is picked *after* the fact — it can only ever contain wins. The honest counterpart: of **all 7 calls published at P ≥ 70%**, 6 were actually more than 15 minutes late (86%).

## Biggest misses

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| 3U 8396 | 2026-11-30 | CSC | CTU | 0.03 | -4.4 | 30 min |
| CA 118 | 2026-12-01 | CCA | PEK | 0.04 | 2.2 | 25 min |
| UO 622 | 2026-11-30 | HKE | HND | 0.04 | -2.8 | 23 min |
| LX 139 | 2026-11-29 | SWR | ZRH | 0.74 | 30.2 | 15 min |
| LX 139 | 2026-11-26 | SWR | ZRH | 0.67 | 27.2 | 14 min |

## By model version

| model_version | n | AUC | Brier | log loss | MAE (min) | first scored | last scored |
|---|---:|---:|---:|---:|---:|---|---|
| e2c2178@2026-11-22T11:25:36+00:00 | 2958 | 0.6477 | 0.1358 | 0.4379 | 13.2 | 2026-11-25T04:23:09+00:00 | 2026-12-01T16:48:38+00:00 |

Live confirmation that a newer model version is actually better takes weeks to accrue at this cron cadence — a version with few matured predictions here is not yet evidence either way.

Model versions in window: {'e2c2178@2026-11-22T11:25:36+00:00': 2958}
