# Live evaluation — predictions vs actuals

Generated 2026-12-29T01:50:08+00:00. Window: flights departed in the last 7 days; per flight, the last prediction written before its actual departure. Matured predictions: **3221**.

Dates 2026-12-22..2026-12-29; observed P(delay > 15) = 0.204; median lead time between last score and departure = 200.1 min.

| predictor | AUC | Brier | log loss | MAE (min) |
|---|---|---|---|---|
| model | 0.6157 | 0.165 | 0.5093 | 16.099 |
| baseline_airline_hour | 0.6 | 0.1631 | 0.5244 | 16.296 |
| naive_rate | 0.5 | 0.1624 | 0.5059 | 13.555 |

Coverage: **3221 of 3342** departures in the window (96.4%) carry a prediction written before they left; the rest were never scored in time and are excluded. They are not a random sample — a flight the cron misses is usually one that departed shortly after being scheduled — so the observed late rate above is the rate among *scored* flights, a little higher than the airport's.

## Model minus airline × hour baseline

Paired bootstrap, 2,000 resamples over the 3221 matured flights.

| metric | delta | 95 % CI | separable from noise? |
|---|---:|---|---|
| auc | +0.0157 | [-0.0044, +0.0368] | no — CI straddles 0 |
| brier | +0.0019 | [-0.0018, +0.0054] | no — CI straddles 0 |
| logloss | -0.0151 | [-0.0367, +0.0035] | no — CI straddles 0 |
| mae | -0.20 | [-0.4387, +0.0421] | no — CI straddles 0 |

None of the margins clear the noise on this much data yet. A metric whose CI straddles 0 is a margin this window cannot distinguish from luck — it is reported, not claimed.

## Per day

| date | n | delayed > 15 | model AUC | baseline AUC | model Brier | model MAE | baseline MAE |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-12-22 † | 345 | 0.3188 | 0.5997 | 0.6469 | 0.2133 | 19.2 | 18.3 |
| 2026-12-23 | 468 | 0.1346 | 0.6958 | 0.6495 | 0.1177 | 11.7 | 13.9 |
| 2026-12-24 | 467 | 0.1927 | 0.6126 | 0.6433 | 0.1660 | 15.7 | 14.2 |
| 2026-12-25 | 477 | 0.1468 | 0.6015 | 0.5537 | 0.1388 | 13.2 | 15.0 |
| 2026-12-26 | 472 | 0.2225 | 0.5994 | 0.5754 | 0.1694 | 15.3 | 16.9 |
| 2026-12-27 | 470 | 0.1766 | 0.5635 | 0.5317 | 0.1778 | 20.4 | 17.4 |
| 2026-12-28 | 481 | 0.2640 | 0.6429 | 0.5949 | 0.1844 | 18.6 | 19.1 |
| 2026-12-29 *† | 41 | 0.2195 | 0.7552 | 0.6198 | 0.1642 | 10.1 | 12.4 |

`*` = thin day (< 100 flights — AUC standard error is large, treat as noise). `†` = partial day (the rolling window starts and ends part-way through a day).

## By forecast horizon (minutes between the last score and the **scheduled** departure)

| horizon | n | delayed > 15 | model AUC | baseline AUC | model MAE |
|---|---:|---:|---:|---:|---:|
| after STD * | 90 | 0.6889 | 0.7094 | 0.5956 | 43.3 |
| < 30 min | 235 | 0.1830 | 0.6678 | 0.6473 | 20.1 |
| 30–120 min | 754 | 0.1976 | 0.5927 | 0.5658 | 15.9 |
| 2–12 h | 2100 | 0.1895 | 0.6251 | 0.6131 | 14.6 |
| > 12 h * | 42 | 0.1190 | 0.5135 | 0.3703 | 13.8 |

`*` = thin bucket (< 100 flights — AUC standard error is large, treat as noise). The horizon is measured against the *timetable*, not the actual departure: `actual_ts - scored_at` would be a function of the delay itself (a flight is only ever scored 6 h before it leaves because it left 6 h late), so bucketing on it would stratify by the outcome. `after STD` = the last score was written after the scheduled time, i.e. the flight was already visibly running late.

## Calibration on live data (10 equal-width probability bins)

| bin | n | pred_mean | obs_rate |
|---|---:|---:|---:|
| 0.0-0.1 | 325 | 0.071 | 0.111 |
| 0.1-0.2 | 787 | 0.151 | 0.151 |
| 0.2-0.3 | 950 | 0.248 | 0.192 |
| 0.3-0.4 | 661 | 0.347 | 0.245 |
| 0.4-0.5 | 309 | 0.440 | 0.269 |
| 0.5-0.6 | 123 | 0.542 | 0.301 |
| 0.6-0.7 | 52 | 0.648 | 0.558 |
| 0.7-0.8 * | 13 | 0.716 | 0.615 |
| 0.9-1.0 * | 1 | 0.911 | 1.000 |

`*` = fewer than 30 flights in the bin: the observed rate moves by 1/n per flight, so these points wander a long way on their own.

## Most confident correct calls

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| RA 410 | 2026-12-22 | RNA | KTM | 0.91 | 72.7 | 98 min |
| BR 872 | 2026-12-27 | EVA | TPE | 0.72 | 31.5 | 24 min |
| VJ 985 | 2026-12-26 | VJC | PQC | 0.72 | 33.2 | 124 min |
| CI 920 | 2026-12-24 | CAL | TPE | 0.71 | 35.5 | 47 min |
| CI 924 | 2026-12-22 | CAL | TPE | 0.71 | 35.9 | 27 min |

That table is picked *after* the fact — it can only ever contain wins. The honest counterpart: of **all 14 calls published at P ≥ 70%**, 9 were actually more than 15 minutes late (64%).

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
| af094b7@2026-12-27T10:17:08+00:00 | 543 | 0.6670 | 0.1837 | 0.5445 | 18.3 | 2026-12-27T13:45:00+00:00 | 2026-12-28T10:08:56+00:00 |
| be592e0@2026-12-13T17:42:08+00:00 | 2678 | 0.6129 | 0.1612 | 0.5022 | 15.7 | 2026-12-21T08:01:24+00:00 | 2026-12-27T06:09:41+00:00 |

Live confirmation that a newer model version is actually better takes weeks to accrue at this cron cadence — a version with few matured predictions here is not yet evidence either way.

Model versions in window: {'af094b7@2026-12-27T10:17:08+00:00': 543, 'be592e0@2026-12-13T17:42:08+00:00': 2678}
