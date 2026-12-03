# Live evaluation — predictions vs actuals

Generated 2026-12-03T19:30:27+00:00. Window: flights departed in the last 7 days; per flight, the last prediction written before its actual departure. Matured predictions: **2932**.

Dates 2026-11-27..2026-12-03; observed P(delay > 15) = 0.1712; median lead time between last score and departure = 376.2 min.

| predictor | AUC | Brier | log loss | MAE (min) |
|---|---|---|---|---|
| model | 0.6538 | 0.1368 | 0.4406 | 13.408 |
| baseline_airline_hour | 0.6169 | 0.1483 | 0.4723 | 16.271 |
| naive_rate | 0.5 | 0.1419 | 0.4578 | 12.456 |

Coverage: **2932 of 2968** departures in the window (98.8%) carry a prediction written before they left; the rest were never scored in time and are excluded. They are not a random sample — a flight the cron misses is usually one that departed shortly after being scheduled — so the observed late rate above is the rate among *scored* flights, a little higher than the airport's.

## Model minus airline × hour baseline

Paired bootstrap, 2,000 resamples over the 2932 matured flights.

| metric | delta | 95 % CI | separable from noise? |
|---|---:|---|---|
| auc | +0.0369 | [+0.0135, +0.0605] | **yes** |
| brier | -0.0115 | [-0.0145, -0.0082] | **yes** |
| logloss | -0.0317 | [-0.0409, -0.0221] | **yes** |
| mae | -2.86 | [-3.1003, -2.6225] | **yes** |

The model is separably better on: auc, brier, logloss, mae. A metric whose CI straddles 0 is a margin this window cannot distinguish from luck — it is reported, not claimed.

## Per day

| date | n | delayed > 15 | model AUC | baseline AUC | model Brier | model MAE | baseline MAE |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-11-27 † | 397 | 0.2217 | 0.6444 | 0.6386 | 0.1631 | 12.8 | 14.8 |
| 2026-11-28 | 428 | 0.1519 | 0.6248 | 0.5785 | 0.1323 | 11.1 | 13.7 |
| 2026-11-29 | 427 | 0.1593 | 0.6114 | 0.5717 | 0.1396 | 14.3 | 17.6 |
| 2026-11-30 | 429 | 0.1515 | 0.6441 | 0.6069 | 0.1257 | 11.3 | 15.5 |
| 2026-12-01 | 421 | 0.1473 | 0.7079 | 0.6317 | 0.1165 | 14.1 | 17.3 |
| 2026-12-02 | 403 | 0.1315 | 0.6332 | 0.6188 | 0.1134 | 14.5 | 18.4 |
| 2026-12-03 † | 427 | 0.2365 | 0.6633 | 0.6541 | 0.1675 | 15.8 | 16.8 |

`†` = partial day (the rolling window starts and ends part-way through a day).

## By forecast horizon (minutes between the last score and the **scheduled** departure)

| horizon | n | delayed > 15 | model AUC | baseline AUC | model MAE |
|---|---:|---:|---:|---:|---:|
| after STD * | 41 | 0.6341 | 0.6051 | 0.5590 | 44.0 |
| < 30 min | 137 | 0.1168 | 0.6808 | 0.6955 | 8.8 |
| 30–120 min | 401 | 0.1746 | 0.6218 | 0.5930 | 11.7 |
| 2–12 h | 1647 | 0.1621 | 0.6477 | 0.6095 | 12.7 |
| > 12 h | 706 | 0.1742 | 0.6940 | 0.6584 | 15.1 |

`*` = thin bucket (< 100 flights — AUC standard error is large, treat as noise). The horizon is measured against the *timetable*, not the actual departure: `actual_ts - scored_at` would be a function of the delay itself (a flight is only ever scored 6 h before it leaves because it left 6 h late), so bucketing on it would stratify by the outcome. `after STD` = the last score was written after the scheduled time, i.e. the flight was already visibly running late.

## Calibration on live data (10 equal-width probability bins)

| bin | n | pred_mean | obs_rate |
|---|---:|---:|---:|
| 0.0-0.1 | 630 | 0.068 | 0.083 |
| 0.1-0.2 | 960 | 0.149 | 0.129 |
| 0.2-0.3 | 802 | 0.244 | 0.200 |
| 0.3-0.4 | 395 | 0.339 | 0.278 |
| 0.4-0.5 | 105 | 0.432 | 0.324 |
| 0.5-0.6 * | 27 | 0.553 | 0.444 |
| 0.6-0.7 * | 10 | 0.632 | 0.800 |
| 0.7-0.8 * | 2 | 0.741 | 0.500 |
| 0.8-0.9 * | 1 | 0.808 | 1.000 |

`*` = fewer than 30 flights in the bin: the observed rate moves by 1/n per flight, so these points wander a long way on their own.

## Most confident correct calls

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| RA 410 | 2026-12-01 | RNA | KTM | 0.81 | 47.0 | 99 min |
| K6 681 | 2026-11-27 | KHV | KTI | 0.74 | 32.4 | 27 min |
| LX 139 | 2026-11-27 | SWR | ZRH | 0.68 | 22.2 | 26 min |
| LX 139 | 2026-11-28 | SWR | ZRH | 0.67 | 24.2 | 34 min |
| LX 139 | 2026-12-03 | SWR | ZRH | 0.67 | 27.6 | 44 min |

That table is picked *after* the fact — it can only ever contain wins. The honest counterpart: of **all 3 calls published at P ≥ 70%**, 2 were actually more than 15 minutes late (67%).

## Biggest misses

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| 3U 8396 | 2026-11-30 | CSC | CTU | 0.03 | -4.4 | 30 min |
| CA 118 | 2026-12-01 | CCA | PEK | 0.04 | 2.2 | 25 min |
| UO 622 | 2026-11-30 | HKE | HND | 0.04 | -2.8 | 23 min |
| LX 139 | 2026-11-29 | SWR | ZRH | 0.74 | 30.2 | 15 min |
| VJ 985 | 2026-12-01 | VJC | PQC | 0.62 | 31.2 | 9 min |

## By model version

| model_version | n | AUC | Brier | log loss | MAE (min) | first scored | last scored |
|---|---:|---:|---:|---:|---:|---|---|
| e2c2178@2026-11-22T11:25:36+00:00 | 2932 | 0.6538 | 0.1368 | 0.4406 | 13.4 | 2026-11-26T15:31:37+00:00 | 2026-12-02T14:14:04+00:00 |

Live confirmation that a newer model version is actually better takes weeks to accrue at this cron cadence — a version with few matured predictions here is not yet evidence either way.

Model versions in window: {'e2c2178@2026-11-22T11:25:36+00:00': 2932}
