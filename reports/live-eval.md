# Live evaluation — predictions vs actuals

Generated 2026-12-07T00:11:09+00:00. Window: flights departed in the last 7 days; per flight, the last prediction written before its actual departure. Matured predictions: **2977**.

Dates 2026-11-30..2026-12-07; observed P(delay > 15) = 0.1592; median lead time between last score and departure = 420.9 min.

| predictor | AUC | Brier | log loss | MAE (min) |
|---|---|---|---|---|
| model | 0.6586 | 0.13 | 0.4245 | 13.163 |
| baseline_airline_hour | 0.6278 | 0.1419 | 0.4586 | 16.159 |
| naive_rate | 0.5 | 0.1339 | 0.4384 | 11.811 |

Coverage: **2977 of 3055** departures in the window (97.5%) carry a prediction written before they left; the rest were never scored in time and are excluded. They are not a random sample — a flight the cron misses is usually one that departed shortly after being scheduled — so the observed late rate above is the rate among *scored* flights, a little higher than the airport's.

## Model minus airline × hour baseline

Paired bootstrap, 2,000 resamples over the 2977 matured flights.

| metric | delta | 95 % CI | separable from noise? |
|---|---:|---|---|
| auc | +0.0308 | [+0.0060, +0.0568] | **yes** |
| brier | -0.0119 | [-0.0150, -0.0088] | **yes** |
| logloss | -0.0341 | [-0.0434, -0.0250] | **yes** |
| mae | -3.00 | [-3.2352, -2.7616] | **yes** |

The model is separably better on: auc, brier, logloss, mae. A metric whose CI straddles 0 is a margin this window cannot distinguish from luck — it is reported, not claimed.

## Per day

| date | n | delayed > 15 | model AUC | baseline AUC | model Brier | model MAE | baseline MAE |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-11-30 † | 363 | 0.1598 | 0.6417 | 0.5988 | 0.1311 | 11.9 | 16.5 |
| 2026-12-01 | 421 | 0.1473 | 0.7079 | 0.6317 | 0.1165 | 14.1 | 17.3 |
| 2026-12-02 | 403 | 0.1315 | 0.6332 | 0.6188 | 0.1134 | 14.5 | 18.4 |
| 2026-12-03 | 428 | 0.2220 | 0.6700 | 0.6478 | 0.1590 | 16.0 | 17.0 |
| 2026-12-04 | 439 | 0.1663 | 0.6591 | 0.6186 | 0.1445 | 13.9 | 15.7 |
| 2026-12-05 | 435 | 0.1241 | 0.6881 | 0.6751 | 0.1157 | 10.6 | 13.8 |
| 2026-12-06 | 447 | 0.1588 | 0.6681 | 0.6272 | 0.1260 | 11.6 | 15.2 |
| 2026-12-07 *† | 41 | 0.1951 | 0.5000 | 0.4886 | 0.1571 | 9.7 | 12.1 |

`*` = thin day (< 100 flights — AUC standard error is large, treat as noise). `†` = partial day (the rolling window starts and ends part-way through a day).

## By forecast horizon (minutes between the last score and the **scheduled** departure)

| horizon | n | delayed > 15 | model AUC | baseline AUC | model MAE |
|---|---:|---:|---:|---:|---:|
| after STD * | 38 | 0.6316 | 0.5149 | 0.3720 | 40.0 |
| < 30 min | 137 | 0.1314 | 0.6097 | 0.5889 | 8.6 |
| 30–120 min | 322 | 0.1894 | 0.7057 | 0.7082 | 12.8 |
| 2–12 h | 1691 | 0.1484 | 0.6630 | 0.6244 | 11.9 |
| > 12 h | 789 | 0.1521 | 0.6694 | 0.6478 | 15.5 |

`*` = thin bucket (< 100 flights — AUC standard error is large, treat as noise). The horizon is measured against the *timetable*, not the actual departure: `actual_ts - scored_at` would be a function of the delay itself (a flight is only ever scored 6 h before it leaves because it left 6 h late), so bucketing on it would stratify by the outcome. `after STD` = the last score was written after the scheduled time, i.e. the flight was already visibly running late.

## Calibration on live data (10 equal-width probability bins)

| bin | n | pred_mean | obs_rate |
|---|---:|---:|---:|
| 0.0-0.1 | 613 | 0.069 | 0.085 |
| 0.1-0.2 | 954 | 0.149 | 0.115 |
| 0.2-0.3 | 822 | 0.246 | 0.162 |
| 0.3-0.4 | 421 | 0.341 | 0.264 |
| 0.4-0.5 | 143 | 0.435 | 0.371 |
| 0.5-0.6 * | 16 | 0.548 | 0.562 |
| 0.6-0.7 * | 7 | 0.639 | 0.714 |
| 0.8-0.9 * | 1 | 0.808 | 1.000 |

`*` = fewer than 30 flights in the bin: the observed rate moves by 1/n per flight, so these points wander a long way on their own.

## Most confident correct calls

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| RA 410 | 2026-12-01 | RNA | KTM | 0.81 | 47.0 | 99 min |
| LX 139 | 2026-12-06 | SWR | ZRH | 0.69 | 25.2 | 23 min |
| LX 139 | 2026-12-03 | SWR | ZRH | 0.67 | 27.6 | 44 min |
| VJ 877 | 2026-12-05 | VJC | SGN | 0.64 | 29.2 | 44 min |
| VJ 877 | 2026-12-03 | VJC | SGN | 0.61 | 36.1 | 25 min |

That table is picked *after* the fact — it can only ever contain wins. The honest counterpart: of **all 1 calls published at P ≥ 70%**, 1 were actually more than 15 minutes late (100%).

## Biggest misses

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| 3U 8396 | 2026-11-30 | CSC | CTU | 0.03 | -4.4 | 30 min |
| CA 118 | 2026-12-01 | CCA | PEK | 0.04 | 2.2 | 25 min |
| HU 706 | 2026-12-05 | CHH | HAK | 0.04 | -4.7 | 19 min |
| LX 139 | 2026-12-04 | SWR | ZRH | 0.63 | 29.1 | 3 min |
| VJ 985 | 2026-12-01 | VJC | PQC | 0.62 | 31.2 | 9 min |

## By model version

| model_version | n | AUC | Brier | log loss | MAE (min) | first scored | last scored |
|---|---:|---:|---:|---:|---:|---|---|
| e2c2178@2026-11-22T11:25:36+00:00 | 2977 | 0.6586 | 0.1300 | 0.4245 | 13.2 | 2026-11-29T03:22:59+00:00 | 2026-12-06T16:41:10+00:00 |

Live confirmation that a newer model version is actually better takes weeks to accrue at this cron cadence — a version with few matured predictions here is not yet evidence either way.

Model versions in window: {'e2c2178@2026-11-22T11:25:36+00:00': 2977}
