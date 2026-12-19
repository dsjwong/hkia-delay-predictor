# Live evaluation — predictions vs actuals

Generated 2026-12-19T21:14:01+00:00. Window: flights departed in the last 7 days; per flight, the last prediction written before its actual departure. Matured predictions: **3140**.

Dates 2026-12-13..2026-12-20; observed P(delay > 15) = 0.2083; median lead time between last score and departure = 250.0 min.

| predictor | AUC | Brier | log loss | MAE (min) |
|---|---|---|---|---|
| model | 0.6492 | 0.1643 | 0.5068 | 17.038 |
| baseline_airline_hour | 0.6202 | 0.162 | 0.514 | 15.424 |
| naive_rate | 0.5 | 0.1649 | 0.5117 | 12.783 |

Coverage: **3140 of 3180** departures in the window (98.7%) carry a prediction written before they left; the rest were never scored in time and are excluded. They are not a random sample — a flight the cron misses is usually one that departed shortly after being scheduled — so the observed late rate above is the rate among *scored* flights, a little higher than the airport's.

## Model minus airline × hour baseline

Paired bootstrap, 2,000 resamples over the 3140 matured flights.

| metric | delta | 95 % CI | separable from noise? |
|---|---:|---|---|
| auc | +0.0290 | [+0.0066, +0.0522] | **yes** |
| brier | +0.0023 | [-0.0017, +0.0064] | no — CI straddles 0 |
| logloss | -0.0072 | [-0.0269, +0.0087] | no — CI straddles 0 |
| mae | +1.61 | [+1.2443, +1.9653] | no — CI straddles 0 |

The model is separably better on: auc. A metric whose CI straddles 0 is a margin this window cannot distinguish from luck — it is reported, not claimed.

## Per day

| date | n | delayed > 15 | model AUC | baseline AUC | model Brier | model MAE | baseline MAE |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-12-13 † | 409 | 0.3203 | 0.6566 | 0.6689 | 0.2067 | 19.9 | 17.5 |
| 2026-12-14 | 446 | 0.1861 | 0.5778 | 0.5514 | 0.1678 | 16.4 | 15.1 |
| 2026-12-15 | 430 | 0.1488 | 0.6104 | 0.6072 | 0.1274 | 11.7 | 13.7 |
| 2026-12-16 | 438 | 0.1712 | 0.5814 | 0.6361 | 0.1457 | 13.0 | 14.6 |
| 2026-12-17 | 450 | 0.1578 | 0.6097 | 0.6159 | 0.1373 | 12.4 | 15.6 |
| 2026-12-18 | 467 | 0.2099 | 0.6329 | 0.5948 | 0.1704 | 18.0 | 14.8 |
| 2026-12-19 | 460 | 0.2630 | 0.7130 | 0.6738 | 0.1886 | 27.2 | 17.0 |
| 2026-12-20 *† | 40 | 0.2750 | 0.2821 | 0.3527 | 0.2499 | 21.9 | 12.8 |

`*` = thin day (< 100 flights — AUC standard error is large, treat as noise). `†` = partial day (the rolling window starts and ends part-way through a day).

## By forecast horizon (minutes between the last score and the **scheduled** departure)

| horizon | n | delayed > 15 | model AUC | baseline AUC | model MAE |
|---|---:|---:|---:|---:|---:|
| after STD * | 60 | 0.6667 | 0.6937 | 0.7150 | 54.2 |
| < 30 min | 183 | 0.1749 | 0.5893 | 0.5915 | 19.2 |
| 30–120 min | 627 | 0.1994 | 0.6404 | 0.5891 | 15.7 |
| 2–12 h | 1793 | 0.2203 | 0.6441 | 0.6200 | 17.5 |
| > 12 h | 477 | 0.1300 | 0.6028 | 0.6302 | 11.6 |

`*` = thin bucket (< 100 flights — AUC standard error is large, treat as noise). The horizon is measured against the *timetable*, not the actual departure: `actual_ts - scored_at` would be a function of the delay itself (a flight is only ever scored 6 h before it leaves because it left 6 h late), so bucketing on it would stratify by the outcome. `after STD` = the last score was written after the scheduled time, i.e. the flight was already visibly running late.

## Calibration on live data (10 equal-width probability bins)

| bin | n | pred_mean | obs_rate |
|---|---:|---:|---:|
| 0.0-0.1 | 320 | 0.070 | 0.106 |
| 0.1-0.2 | 758 | 0.152 | 0.135 |
| 0.2-0.3 | 720 | 0.247 | 0.183 |
| 0.3-0.4 | 600 | 0.346 | 0.210 |
| 0.4-0.5 | 468 | 0.445 | 0.276 |
| 0.5-0.6 | 197 | 0.542 | 0.416 |
| 0.6-0.7 | 55 | 0.642 | 0.582 |
| 0.7-0.8 * | 19 | 0.759 | 0.737 |
| 0.8-0.9 * | 3 | 0.829 | 1.000 |

`*` = fewer than 30 flights in the bin: the observed rate moves by 1/n per flight, so these points wander a long way on their own.

## Most confident correct calls

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| RA 410 | 2026-12-15 | RNA | KTM | 0.86 | 68.8 | 111 min |
| LX 139 | 2026-12-13 | SWR | ZRH | 0.82 | 34.4 | 22 min |
| VJ 877 | 2026-12-13 | VJC | SGN | 0.81 | 43.4 | 152 min |
| JX 236 | 2026-12-13 | SJX | TPE | 0.80 | 36.5 | 40 min |
| TG 639 | 2026-12-13 | THA | BKK | 0.79 | 33.2 | 48 min |

That table is picked *after* the fact — it can only ever contain wins. The honest counterpart: of **all 22 calls published at P ≥ 70%**, 17 were actually more than 15 minutes late (77%).

## Biggest misses

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| UO 854 | 2026-12-16 | HKE | NRT | 0.04 | -5.6 | 66 min |
| TW 640 | 2026-12-15 | TWB | PUS | 0.05 | 0.7 | 29 min |
| CA 118 | 2026-12-15 | CCA | PEK | 0.05 | 5.4 | 27 min |
| QF 128 | 2026-12-13 | QFA | SYD | 0.79 | 37.6 | 15 min |
| LX 139 | 2026-12-18 | SWR | ZRH | 0.79 | 43.1 | 11 min |

## By model version

| model_version | n | AUC | Brier | log loss | MAE (min) | first scored | last scored |
|---|---:|---:|---:|---:|---:|---|---|
| be592e0@2026-12-13T17:42:08+00:00 | 2671 | 0.6348 | 0.1573 | 0.4912 | 16.6 | 2026-12-13T23:56:56+00:00 | 2026-12-19T14:48:12+00:00 |
| e2c2178@2026-11-22T11:25:36+00:00 | 469 | 0.6504 | 0.2043 | 0.5955 | 19.3 | 2026-12-12T19:06:56+00:00 | 2026-12-13T08:01:55+00:00 |

Live confirmation that a newer model version is actually better takes weeks to accrue at this cron cadence — a version with few matured predictions here is not yet evidence either way.

Model versions in window: {'be592e0@2026-12-13T17:42:08+00:00': 2671, 'e2c2178@2026-11-22T11:25:36+00:00': 469}
