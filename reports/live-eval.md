# Live evaluation — predictions vs actuals

Generated 2026-12-22T00:31:34+00:00. Window: flights departed in the last 7 days; per flight, the last prediction written before its actual departure. Matured predictions: **3168**.

Dates 2026-12-15..2026-12-22; observed P(delay > 15) = 0.2105; median lead time between last score and departure = 189.1 min.

| predictor | AUC | Brier | log loss | MAE (min) |
|---|---|---|---|---|
| model | 0.639 | 0.1638 | 0.5064 | 16.583 |
| baseline_airline_hour | 0.6181 | 0.1638 | 0.5257 | 15.624 |
| naive_rate | 0.5 | 0.1662 | 0.5147 | 13.168 |

Coverage: **3168 of 3243** departures in the window (97.7%) carry a prediction written before they left; the rest were never scored in time and are excluded. They are not a random sample — a flight the cron misses is usually one that departed shortly after being scheduled — so the observed late rate above is the rate among *scored* flights, a little higher than the airport's.

## Model minus airline × hour baseline

Paired bootstrap, 2,000 resamples over the 3168 matured flights.

| metric | delta | 95 % CI | separable from noise? |
|---|---:|---|---|
| auc | +0.0209 | [-0.0008, +0.0431] | no — CI straddles 0 |
| brier | +0.0000 | [-0.0038, +0.0037] | no — CI straddles 0 |
| logloss | -0.0193 | [-0.0412, -0.0008] | **yes** |
| mae | +0.96 | [+0.6185, +1.2996] | no — CI straddles 0 |

The model is separably better on: logloss. A metric whose CI straddles 0 is a margin this window cannot distinguish from luck — it is reported, not claimed.

## Per day

| date | n | delayed > 15 | model AUC | baseline AUC | model Brier | model MAE | baseline MAE |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-12-15 † | 355 | 0.1408 | 0.6536 | 0.6539 | 0.1217 | 12.0 | 14.2 |
| 2026-12-16 | 438 | 0.1712 | 0.5814 | 0.6361 | 0.1457 | 13.0 | 14.6 |
| 2026-12-17 | 450 | 0.1578 | 0.6097 | 0.6159 | 0.1373 | 12.4 | 15.6 |
| 2026-12-18 | 467 | 0.2099 | 0.6329 | 0.5948 | 0.1704 | 18.0 | 14.8 |
| 2026-12-19 | 460 | 0.2630 | 0.7130 | 0.6738 | 0.1886 | 27.2 | 17.0 |
| 2026-12-20 | 463 | 0.2678 | 0.5816 | 0.6051 | 0.1980 | 16.9 | 16.0 |
| 2026-12-21 | 472 | 0.2521 | 0.6327 | 0.5875 | 0.1794 | 16.4 | 17.4 |
| 2026-12-22 *† | 63 | 0.1429 | 0.6296 | 0.6152 | 0.1152 | 9.5 | 10.9 |

`*` = thin day (< 100 flights — AUC standard error is large, treat as noise). `†` = partial day (the rolling window starts and ends part-way through a day).

## By forecast horizon (minutes between the last score and the **scheduled** departure)

| horizon | n | delayed > 15 | model AUC | baseline AUC | model MAE |
|---|---:|---:|---:|---:|---:|
| after STD * | 90 | 0.7111 | 0.5986 | 0.6118 | 61.4 |
| < 30 min | 226 | 0.1858 | 0.4903 | 0.5648 | 16.8 |
| 30–120 min | 794 | 0.2229 | 0.6445 | 0.5991 | 15.3 |
| 2–12 h | 1660 | 0.2012 | 0.6627 | 0.6327 | 15.9 |
| > 12 h | 398 | 0.1256 | 0.5922 | 0.6753 | 11.5 |

`*` = thin bucket (< 100 flights — AUC standard error is large, treat as noise). The horizon is measured against the *timetable*, not the actual departure: `actual_ts - scored_at` would be a function of the delay itself (a flight is only ever scored 6 h before it leaves because it left 6 h late), so bucketing on it would stratify by the outcome. `after STD` = the last score was written after the scheduled time, i.e. the flight was already visibly running late.

## Calibration on live data (10 equal-width probability bins)

| bin | n | pred_mean | obs_rate |
|---|---:|---:|---:|
| 0.0-0.1 | 352 | 0.070 | 0.108 |
| 0.1-0.2 | 794 | 0.152 | 0.155 |
| 0.2-0.3 | 810 | 0.248 | 0.185 |
| 0.3-0.4 | 610 | 0.347 | 0.225 |
| 0.4-0.5 | 379 | 0.446 | 0.277 |
| 0.5-0.6 | 156 | 0.544 | 0.429 |
| 0.6-0.7 | 52 | 0.644 | 0.654 |
| 0.7-0.8 * | 14 | 0.743 | 0.857 |
| 0.8-0.9 * | 1 | 0.858 | 1.000 |

`*` = fewer than 30 flights in the bin: the observed rate moves by 1/n per flight, so these points wander a long way on their own.

## Most confident correct calls

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| RA 410 | 2026-12-15 | RNA | KTM | 0.86 | 68.8 | 111 min |
| BR 872 | 2026-12-19 | EVA | TPE | 0.78 | 49.1 | 119 min |
| BR 870 | 2026-12-19 | EVA | TPE | 0.77 | 50.2 | 52 min |
| BR 858 | 2026-12-19 | EVA | TPE | 0.76 | 47.6 | 63 min |
| CI 920 | 2026-12-19 | CAL | TPE | 0.74 | 46.7 | 47 min |

That table is picked *after* the fact — it can only ever contain wins. The honest counterpart: of **all 15 calls published at P ≥ 70%**, 13 were actually more than 15 minutes late (87%).

## Biggest misses

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| UO 854 | 2026-12-16 | HKE | NRT | 0.04 | -5.6 | 66 min |
| QR 815 | 2026-12-21 | QTR | DOH | 0.04 | 4.3 | 61 min |
| UO 704 | 2026-12-20 | HKE | BKK | 0.05 | 1.4 | 39 min |
| LX 139 | 2026-12-18 | SWR | ZRH | 0.79 | 43.1 | 11 min |
| LX 139 | 2026-12-16 | SWR | ZRH | 0.73 | 27.1 | 9 min |

## By model version

| model_version | n | AUC | Brier | log loss | MAE (min) | first scored | last scored |
|---|---:|---:|---:|---:|---:|---|---|
| be592e0@2026-12-13T17:42:08+00:00 | 3168 | 0.6390 | 0.1638 | 0.5064 | 16.6 | 2026-12-13T23:56:56+00:00 | 2026-12-21T18:00:55+00:00 |

Live confirmation that a newer model version is actually better takes weeks to accrue at this cron cadence — a version with few matured predictions here is not yet evidence either way.

Model versions in window: {'be592e0@2026-12-13T17:42:08+00:00': 3168}
