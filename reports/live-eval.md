# Live evaluation — predictions vs actuals

Generated 2026-12-06T00:00:29+00:00. Window: flights departed in the last 7 days; per flight, the last prediction written before its actual departure. Matured predictions: **2962**.

Dates 2026-11-29..2026-12-06; observed P(delay > 15) = 0.1577; median lead time between last score and departure = 438.4 min.

| predictor | AUC | Brier | log loss | MAE (min) |
|---|---|---|---|---|
| model | 0.6506 | 0.1312 | 0.4276 | 13.551 |
| baseline_airline_hour | 0.6194 | 0.1425 | 0.4605 | 16.507 |
| naive_rate | 0.5 | 0.1328 | 0.4358 | 12.175 |

Coverage: **2962 of 3024** departures in the window (98.0%) carry a prediction written before they left; the rest were never scored in time and are excluded. They are not a random sample — a flight the cron misses is usually one that departed shortly after being scheduled — so the observed late rate above is the rate among *scored* flights, a little higher than the airport's.

## Model minus airline × hour baseline

Paired bootstrap, 2,000 resamples over the 2962 matured flights.

| metric | delta | 95 % CI | separable from noise? |
|---|---:|---|---|
| auc | +0.0312 | [+0.0053, +0.0557] | **yes** |
| brier | -0.0113 | [-0.0141, -0.0083] | **yes** |
| logloss | -0.0329 | [-0.0411, -0.0236] | **yes** |
| mae | -2.96 | [-3.1823, -2.7200] | **yes** |

The model is separably better on: auc, brier, logloss, mae. A metric whose CI straddles 0 is a margin this window cannot distinguish from luck — it is reported, not claimed.

## Per day

| date | n | delayed > 15 | model AUC | baseline AUC | model Brier | model MAE | baseline MAE |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-11-29 † | 378 | 0.1561 | 0.6005 | 0.5661 | 0.1408 | 15.1 | 18.6 |
| 2026-11-30 | 429 | 0.1515 | 0.6441 | 0.6069 | 0.1257 | 11.3 | 15.5 |
| 2026-12-01 | 421 | 0.1473 | 0.7079 | 0.6317 | 0.1165 | 14.1 | 17.3 |
| 2026-12-02 | 403 | 0.1315 | 0.6332 | 0.6188 | 0.1134 | 14.5 | 18.4 |
| 2026-12-03 | 428 | 0.2220 | 0.6700 | 0.6478 | 0.1590 | 16.0 | 17.0 |
| 2026-12-04 | 439 | 0.1663 | 0.6591 | 0.6186 | 0.1445 | 13.9 | 15.7 |
| 2026-12-05 | 435 | 0.1241 | 0.6881 | 0.6751 | 0.1157 | 10.6 | 13.8 |
| 2026-12-06 *† | 29 | 0.2069 | 0.5870 | 0.4275 | 0.1703 | 9.5 | 11.6 |

`*` = thin day (< 100 flights — AUC standard error is large, treat as noise). `†` = partial day (the rolling window starts and ends part-way through a day).

## By forecast horizon (minutes between the last score and the **scheduled** departure)

| horizon | n | delayed > 15 | model AUC | baseline AUC | model MAE |
|---|---:|---:|---:|---:|---:|
| after STD * | 34 | 0.7059 | 0.6125 | 0.5292 | 42.5 |
| < 30 min | 118 | 0.1102 | 0.7004 | 0.6447 | 8.3 |
| 30–120 min | 328 | 0.1585 | 0.6533 | 0.6388 | 12.8 |
| 2–12 h | 1671 | 0.1514 | 0.6429 | 0.6111 | 12.7 |
| > 12 h | 811 | 0.1541 | 0.6665 | 0.6414 | 15.1 |

`*` = thin bucket (< 100 flights — AUC standard error is large, treat as noise). The horizon is measured against the *timetable*, not the actual departure: `actual_ts - scored_at` would be a function of the delay itself (a flight is only ever scored 6 h before it leaves because it left 6 h late), so bucketing on it would stratify by the outcome. `after STD` = the last score was written after the scheduled time, i.e. the flight was already visibly running late.

## Calibration on live data (10 equal-width probability bins)

| bin | n | pred_mean | obs_rate |
|---|---:|---:|---:|
| 0.0-0.1 | 602 | 0.069 | 0.080 |
| 0.1-0.2 | 920 | 0.149 | 0.121 |
| 0.2-0.3 | 795 | 0.245 | 0.160 |
| 0.3-0.4 | 465 | 0.341 | 0.254 |
| 0.4-0.5 | 153 | 0.435 | 0.327 |
| 0.5-0.6 * | 19 | 0.556 | 0.421 |
| 0.6-0.7 * | 6 | 0.635 | 0.667 |
| 0.7-0.8 * | 1 | 0.742 | 0.000 |
| 0.8-0.9 * | 1 | 0.808 | 1.000 |

`*` = fewer than 30 flights in the bin: the observed rate moves by 1/n per flight, so these points wander a long way on their own.

## Most confident correct calls

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| RA 410 | 2026-12-01 | RNA | KTM | 0.81 | 47.0 | 99 min |
| LX 139 | 2026-12-03 | SWR | ZRH | 0.67 | 27.6 | 44 min |
| VJ 877 | 2026-12-05 | VJC | SGN | 0.64 | 29.2 | 44 min |
| VJ 877 | 2026-11-29 | VJC | SGN | 0.64 | 25.6 | 180 min |
| VJ 877 | 2026-12-03 | VJC | SGN | 0.61 | 36.1 | 25 min |

That table is picked *after* the fact — it can only ever contain wins. The honest counterpart: of **all 2 calls published at P ≥ 70%**, 1 were actually more than 15 minutes late (50%).

## Biggest misses

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| 3U 8396 | 2026-11-30 | CSC | CTU | 0.03 | -4.4 | 30 min |
| CA 118 | 2026-12-01 | CCA | PEK | 0.04 | 2.2 | 25 min |
| HU 706 | 2026-12-05 | CHH | HAK | 0.04 | -4.7 | 19 min |
| LX 139 | 2026-11-29 | SWR | ZRH | 0.74 | 30.2 | 15 min |
| LX 139 | 2026-12-04 | SWR | ZRH | 0.63 | 29.1 | 3 min |

## By model version

| model_version | n | AUC | Brier | log loss | MAE (min) | first scored | last scored |
|---|---:|---:|---:|---:|---:|---|---|
| e2c2178@2026-11-22T11:25:36+00:00 | 2962 | 0.6506 | 0.1312 | 0.4276 | 13.6 | 2026-11-28T00:17:29+00:00 | 2026-12-05T09:20:28+00:00 |

Live confirmation that a newer model version is actually better takes weeks to accrue at this cron cadence — a version with few matured predictions here is not yet evidence either way.

Model versions in window: {'e2c2178@2026-11-22T11:25:36+00:00': 2962}
