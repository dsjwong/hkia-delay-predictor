# Live evaluation — predictions vs actuals

Generated 2026-11-30T00:07:18+00:00. Window: flights departed in the last 7 days; per flight, the last prediction written before its actual departure. Matured predictions: **2916**.

Dates 2026-11-23..2026-11-30; observed P(delay > 15) = 0.1715; median lead time between last score and departure = 230.6 min.

| predictor | AUC | Brier | log loss | MAE (min) |
|---|---|---|---|---|
| model | 0.6389 | 0.1403 | 0.4486 | 12.391 |
| baseline_airline_hour | 0.6123 | 0.1496 | 0.4758 | 14.975 |
| naive_rate | 0.5 | 0.1421 | 0.4582 | 11.106 |

Coverage: **2916 of 2977** departures in the window (98.0%) carry a prediction written before they left; the rest were never scored in time and are excluded. They are not a random sample — a flight the cron misses is usually one that departed shortly after being scheduled — so the observed late rate above is the rate among *scored* flights, a little higher than the airport's.

## Model minus airline × hour baseline

Paired bootstrap, 2,000 resamples over the 2916 matured flights.

| metric | delta | 95 % CI | separable from noise? |
|---|---:|---|---|
| auc | +0.0266 | [+0.0020, +0.0503] | **yes** |
| brier | -0.0093 | [-0.0124, -0.0062] | **yes** |
| logloss | -0.0272 | [-0.0358, -0.0182] | **yes** |
| mae | -2.58 | [-2.8533, -2.3095] | **yes** |

The model is separably better on: auc, brier, logloss, mae. A metric whose CI straddles 0 is a margin this window cannot distinguish from luck — it is reported, not claimed.

## Per day

| date | n | delayed > 15 | model AUC | baseline AUC | model Brier | model MAE | baseline MAE |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-11-23 † | 365 | 0.1562 | 0.6010 | 0.5843 | 0.1340 | 11.7 | 16.5 |
| 2026-11-24 | 404 | 0.1634 | 0.6589 | 0.5917 | 0.1365 | 12.9 | 15.2 |
| 2026-11-25 | 411 | 0.1411 | 0.7359 | 0.6809 | 0.1116 | 9.6 | 13.4 |
| 2026-11-26 | 410 | 0.2220 | 0.5964 | 0.6257 | 0.1740 | 15.8 | 15.6 |
| 2026-11-27 | 432 | 0.2060 | 0.6630 | 0.6596 | 0.1534 | 12.5 | 14.5 |
| 2026-11-28 | 428 | 0.1519 | 0.6248 | 0.5785 | 0.1323 | 11.1 | 13.7 |
| 2026-11-29 | 426 | 0.1573 | 0.6089 | 0.5732 | 0.1388 | 13.4 | 16.7 |
| 2026-11-30 *† | 40 | 0.1750 | 0.5584 | 0.4870 | 0.1477 | 8.3 | 10.3 |

`*` = thin day (< 100 flights — AUC standard error is large, treat as noise). `†` = partial day (the rolling window starts and ends part-way through a day).

## By forecast horizon (minutes between the last score and the **scheduled** departure)

| horizon | n | delayed > 15 | model AUC | baseline AUC | model MAE |
|---|---:|---:|---:|---:|---:|
| after STD * | 52 | 0.7308 | 0.5489 | 0.5498 | 43.2 |
| < 30 min | 181 | 0.1713 | 0.7111 | 0.6544 | 10.7 |
| 30–120 min | 612 | 0.1634 | 0.6155 | 0.5702 | 10.6 |
| 2–12 h | 1984 | 0.1598 | 0.6370 | 0.6194 | 12.4 |
| > 12 h * | 87 | 0.1609 | 0.7583 | 0.6791 | 9.6 |

`*` = thin bucket (< 100 flights — AUC standard error is large, treat as noise). The horizon is measured against the *timetable*, not the actual departure: `actual_ts - scored_at` would be a function of the delay itself (a flight is only ever scored 6 h before it leaves because it left 6 h late), so bucketing on it would stratify by the outcome. `after STD` = the last score was written after the scheduled time, i.e. the flight was already visibly running late.

## Calibration on live data (10 equal-width probability bins)

| bin | n | pred_mean | obs_rate |
|---|---:|---:|---:|
| 0.0-0.1 | 577 | 0.069 | 0.085 |
| 0.1-0.2 | 964 | 0.150 | 0.137 |
| 0.2-0.3 | 755 | 0.246 | 0.211 |
| 0.3-0.4 | 428 | 0.342 | 0.220 |
| 0.4-0.5 | 127 | 0.435 | 0.299 |
| 0.5-0.6 | 38 | 0.546 | 0.289 |
| 0.6-0.7 * | 20 | 0.631 | 0.600 |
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
| EY 871 | 2026-11-29 | ETD | AUH | 0.04 | 3.2 | 95 min |
| CA 794 | 2026-11-23 | CCA | HGH | 0.04 | 3.9 | 27 min |
| EK 383 | 2026-11-28 | UAE | DXB | 0.04 | 2.4 | 24 min |
| RA 410 | 2026-11-25 | RNA | KTM | 0.85 | 50.9 | -7 min |
| LX 139 | 2026-11-29 | SWR | ZRH | 0.74 | 30.2 | 15 min |

## By model version

| model_version | n | AUC | Brier | log loss | MAE (min) | first scored | last scored |
|---|---:|---:|---:|---:|---:|---|---|
| e2c2178@2026-11-22T11:25:36+00:00 | 2910 | 0.6382 | 0.1406 | 0.4493 | 12.4 | 2026-11-22T17:57:19+00:00 | 2026-11-29T12:16:55+00:00 |
| f6ae66c@2026-11-01T10:28:21+00:00 * | 6 | — | 0.0078 | 0.0893 | 5.4 | 2026-11-22T02:44:06+00:00 | 2026-11-22T10:28:12+00:00 |

`*` = thin (< 100 flights — AUC standard error is large, treat as noise). Live confirmation that a newer model version is actually better takes weeks to accrue at this cron cadence — a version with few matured predictions here is not yet evidence either way.

Model versions in window: {'e2c2178@2026-11-22T11:25:36+00:00': 2910, 'f6ae66c@2026-11-01T10:28:21+00:00': 6}
