# Live evaluation — predictions vs actuals

Generated 2026-12-01T08:32:06+00:00. Window: flights departed in the last 7 days; per flight, the last prediction written before its actual departure. Matured predictions: **2744**.

Dates 2026-11-24..2026-12-01; observed P(delay > 15) = 0.1716; median lead time between last score and departure = 240.6 min.

| predictor | AUC | Brier | log loss | MAE (min) |
|---|---|---|---|---|
| model | 0.654 | 0.1386 | 0.4434 | 12.406 |
| baseline_airline_hour | 0.625 | 0.1484 | 0.4722 | 14.992 |
| naive_rate | 0.5 | 0.1422 | 0.4585 | 11.262 |

Coverage: **2744 of 3016** departures in the window (91.0%) carry a prediction written before they left; the rest were never scored in time and are excluded. They are not a random sample — a flight the cron misses is usually one that departed shortly after being scheduled — so the observed late rate above is the rate among *scored* flights, a little higher than the airport's.

## Model minus airline × hour baseline

Paired bootstrap, 2,000 resamples over the 2744 matured flights.

| metric | delta | 95 % CI | separable from noise? |
|---|---:|---|---|
| auc | +0.0290 | [+0.0059, +0.0536] | **yes** |
| brier | -0.0098 | [-0.0129, -0.0067] | **yes** |
| logloss | -0.0288 | [-0.0376, -0.0198] | **yes** |
| mae | -2.59 | [-2.8487, -2.3274] | **yes** |

The model is separably better on: auc, brier, logloss, mae. A metric whose CI straddles 0 is a margin this window cannot distinguish from luck — it is reported, not claimed.

## Per day

| date | n | delayed > 15 | model AUC | baseline AUC | model Brier | model MAE | baseline MAE |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-11-24 † | 133 | 0.2105 | 0.7328 | 0.6357 | 0.1521 | 14.8 | 17.7 |
| 2026-11-25 | 411 | 0.1411 | 0.7359 | 0.6809 | 0.1116 | 9.6 | 13.4 |
| 2026-11-26 | 410 | 0.2220 | 0.5964 | 0.6257 | 0.1740 | 15.8 | 15.6 |
| 2026-11-27 | 432 | 0.2060 | 0.6630 | 0.6596 | 0.1534 | 12.5 | 14.5 |
| 2026-11-28 | 428 | 0.1519 | 0.6248 | 0.5785 | 0.1323 | 11.1 | 13.7 |
| 2026-11-29 | 427 | 0.1593 | 0.6114 | 0.5717 | 0.1396 | 14.3 | 17.6 |
| 2026-11-30 | 429 | 0.1515 | 0.6441 | 0.6069 | 0.1257 | 11.3 | 15.5 |
| 2026-12-01 *† | 74 | 0.0946 | 0.6119 | 0.5959 | 0.0870 | 7.1 | 8.7 |

`*` = thin day (< 100 flights — AUC standard error is large, treat as noise). `†` = partial day (the rolling window starts and ends part-way through a day).

## By forecast horizon (minutes between the last score and the **scheduled** departure)

| horizon | n | delayed > 15 | model AUC | baseline AUC | model MAE |
|---|---:|---:|---:|---:|---:|
| after STD * | 44 | 0.7273 | 0.6120 | 0.4870 | 43.2 |
| < 30 min | 170 | 0.1588 | 0.7656 | 0.6958 | 9.9 |
| 30–120 min | 545 | 0.1633 | 0.6411 | 0.6038 | 10.5 |
| 2–12 h | 1848 | 0.1656 | 0.6443 | 0.6270 | 12.7 |
| > 12 h | 137 | 0.1241 | 0.7270 | 0.6569 | 8.6 |

`*` = thin bucket (< 100 flights — AUC standard error is large, treat as noise). The horizon is measured against the *timetable*, not the actual departure: `actual_ts - scored_at` would be a function of the delay itself (a flight is only ever scored 6 h before it leaves because it left 6 h late), so bucketing on it would stratify by the outcome. `after STD` = the last score was written after the scheduled time, i.e. the flight was already visibly running late.

## Calibration on live data (10 equal-width probability bins)

| bin | n | pred_mean | obs_rate |
|---|---:|---:|---:|
| 0.0-0.1 | 571 | 0.068 | 0.077 |
| 0.1-0.2 | 896 | 0.150 | 0.133 |
| 0.2-0.3 | 736 | 0.245 | 0.216 |
| 0.3-0.4 | 371 | 0.343 | 0.245 |
| 0.4-0.5 | 113 | 0.432 | 0.283 |
| 0.5-0.6 | 31 | 0.552 | 0.323 |
| 0.6-0.7 * | 19 | 0.633 | 0.579 |
| 0.7-0.8 * | 5 | 0.733 | 0.800 |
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

That table is picked *after* the fact — it can only ever contain wins. The honest counterpart: of **all 7 calls published at P ≥ 70%**, 5 were actually more than 15 minutes late (71%).

## Biggest misses

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| 3U 8396 | 2026-11-30 | CSC | CTU | 0.03 | -4.4 | 30 min |
| UO 622 | 2026-11-30 | HKE | HND | 0.04 | -2.8 | 23 min |
| EY 871 | 2026-11-29 | ETD | AUH | 0.04 | 3.2 | 95 min |
| RA 410 | 2026-11-25 | RNA | KTM | 0.85 | 50.9 | -7 min |
| LX 139 | 2026-11-29 | SWR | ZRH | 0.74 | 30.2 | 15 min |

## By model version

| model_version | n | AUC | Brier | log loss | MAE (min) | first scored | last scored |
|---|---:|---:|---:|---:|---:|---|---|
| e2c2178@2026-11-22T11:25:36+00:00 | 2744 | 0.6540 | 0.1386 | 0.4434 | 12.4 | 2026-11-23T13:47:59+00:00 | 2026-11-30T11:57:56+00:00 |

Live confirmation that a newer model version is actually better takes weeks to accrue at this cron cadence — a version with few matured predictions here is not yet evidence either way.

Model versions in window: {'e2c2178@2026-11-22T11:25:36+00:00': 2744}
