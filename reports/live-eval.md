# Live evaluation — predictions vs actuals

Generated 2026-12-29T23:31:54+00:00. Window: flights departed in the last 7 days; per flight, the last prediction written before its actual departure. Matured predictions: **3294**.

Dates 2026-12-23..2026-12-30; observed P(delay > 15) = 0.184; median lead time between last score and departure = 204.0 min.

| predictor | AUC | Brier | log loss | MAE (min) |
|---|---|---|---|---|
| model | 0.6257 | 0.1534 | 0.4809 | 15.075 |
| baseline_airline_hour | 0.6002 | 0.1535 | 0.5017 | 15.808 |
| naive_rate | 0.5 | 0.1501 | 0.4774 | 12.684 |

Coverage: **3294 of 3340** departures in the window (98.6%) carry a prediction written before they left; the rest were never scored in time and are excluded. They are not a random sample — a flight the cron misses is usually one that departed shortly after being scheduled — so the observed late rate above is the rate among *scored* flights, a little higher than the airport's.

## Model minus airline × hour baseline

Paired bootstrap, 2,000 resamples over the 3294 matured flights.

| metric | delta | 95 % CI | separable from noise? |
|---|---:|---|---|
| auc | +0.0255 | [+0.0035, +0.0483] | **yes** |
| brier | -0.0001 | [-0.0035, +0.0032] | no — CI straddles 0 |
| logloss | -0.0208 | [-0.0416, -0.0033] | **yes** |
| mae | -0.73 | [-0.9666, -0.4883] | **yes** |

The model is separably better on: auc, logloss, mae. A metric whose CI straddles 0 is a margin this window cannot distinguish from luck — it is reported, not claimed.

## Per day

| date | n | delayed > 15 | model AUC | baseline AUC | model Brier | model MAE | baseline MAE |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-12-23 † | 423 | 0.1371 | 0.7026 | 0.6644 | 0.1197 | 11.8 | 14.1 |
| 2026-12-24 | 467 | 0.1927 | 0.6126 | 0.6433 | 0.1660 | 15.7 | 14.2 |
| 2026-12-25 | 477 | 0.1468 | 0.6015 | 0.5537 | 0.1388 | 13.2 | 15.0 |
| 2026-12-26 | 472 | 0.2225 | 0.5994 | 0.5754 | 0.1694 | 15.3 | 16.9 |
| 2026-12-27 | 470 | 0.1766 | 0.5635 | 0.5317 | 0.1778 | 20.4 | 17.4 |
| 2026-12-28 | 481 | 0.2640 | 0.6429 | 0.5949 | 0.1844 | 18.6 | 19.1 |
| 2026-12-29 | 467 | 0.1478 | 0.7083 | 0.6679 | 0.1189 | 10.8 | 14.1 |
| 2026-12-30 *† | 37 | 0.1081 | 0.8485 | 0.7689 | 0.0816 | 8.0 | 10.4 |

`*` = thin day (< 100 flights — AUC standard error is large, treat as noise). `†` = partial day (the rolling window starts and ends part-way through a day).

## By forecast horizon (minutes between the last score and the **scheduled** departure)

| horizon | n | delayed > 15 | model AUC | baseline AUC | model MAE |
|---|---:|---:|---:|---:|---:|
| after STD * | 92 | 0.6957 | 0.7151 | 0.6197 | 45.4 |
| < 30 min | 239 | 0.1799 | 0.6949 | 0.6484 | 17.6 |
| 30–120 min | 738 | 0.1680 | 0.6046 | 0.5612 | 14.2 |
| 2–12 h | 2146 | 0.1696 | 0.6266 | 0.6072 | 14.0 |
| > 12 h * | 79 | 0.1392 | 0.6437 | 0.5394 | 10.0 |

`*` = thin bucket (< 100 flights — AUC standard error is large, treat as noise). The horizon is measured against the *timetable*, not the actual departure: `actual_ts - scored_at` would be a function of the delay itself (a flight is only ever scored 6 h before it leaves because it left 6 h late), so bucketing on it would stratify by the outcome. `after STD` = the last score was written after the scheduled time, i.e. the flight was already visibly running late.

## Calibration on live data (10 equal-width probability bins)

| bin | n | pred_mean | obs_rate |
|---|---:|---:|---:|
| 0.0-0.1 | 356 | 0.070 | 0.087 |
| 0.1-0.2 | 864 | 0.152 | 0.133 |
| 0.2-0.3 | 1027 | 0.246 | 0.178 |
| 0.3-0.4 | 615 | 0.346 | 0.239 |
| 0.4-0.5 | 273 | 0.441 | 0.249 |
| 0.5-0.6 | 105 | 0.541 | 0.314 |
| 0.6-0.7 | 43 | 0.642 | 0.535 |
| 0.7-0.8 * | 11 | 0.717 | 0.545 |

`*` = fewer than 30 flights in the bin: the observed rate moves by 1/n per flight, so these points wander a long way on their own.

## Most confident correct calls

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| BR 872 | 2026-12-27 | EVA | TPE | 0.72 | 31.5 | 24 min |
| VJ 985 | 2026-12-26 | VJC | PQC | 0.72 | 33.2 | 124 min |
| CI 920 | 2026-12-24 | CAL | TPE | 0.71 | 35.5 | 47 min |
| RA 410 | 2026-12-29 | RNA | KTM | 0.71 | 57.8 | 187 min |
| JX 236 | 2026-12-27 | SJX | TPE | 0.71 | 32.8 | 20 min |

That table is picked *after* the fact — it can only ever contain wins. The honest counterpart: of **all 11 calls published at P ≥ 70%**, 6 were actually more than 15 minutes late (55%).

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
| af094b7@2026-12-27T10:17:08+00:00 | 1006 | 0.7001 | 0.1507 | 0.4661 | 14.7 | 2026-12-27T13:45:00+00:00 | 2026-12-29T11:24:33+00:00 |
| be592e0@2026-12-13T17:42:08+00:00 | 2288 | 0.6057 | 0.1545 | 0.4874 | 15.2 | 2026-12-22T14:42:22+00:00 | 2026-12-27T06:09:41+00:00 |

Live confirmation that a newer model version is actually better takes weeks to accrue at this cron cadence — a version with few matured predictions here is not yet evidence either way.

Model versions in window: {'af094b7@2026-12-27T10:17:08+00:00': 1006, 'be592e0@2026-12-13T17:42:08+00:00': 2288}
