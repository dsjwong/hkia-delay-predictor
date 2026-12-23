# Live evaluation — predictions vs actuals

Generated 2026-12-23T22:53:36+00:00. Window: flights departed in the last 7 days; per flight, the last prediction written before its actual departure. Matured predictions: **3249**.

Dates 2026-12-17..2026-12-24; observed P(delay > 15) = 0.2235; median lead time between last score and departure = 163.5 min.

| predictor | AUC | Brier | log loss | MAE (min) |
|---|---|---|---|---|
| model | 0.6454 | 0.1692 | 0.5186 | 17.05 |
| baseline_airline_hour | 0.6227 | 0.1694 | 0.5419 | 15.966 |
| naive_rate | 0.5 | 0.1735 | 0.5312 | 13.891 |

Coverage: **3249 of 3286** departures in the window (98.9%) carry a prediction written before they left; the rest were never scored in time and are excluded. They are not a random sample — a flight the cron misses is usually one that departed shortly after being scheduled — so the observed late rate above is the rate among *scored* flights, a little higher than the airport's.

## Model minus airline × hour baseline

Paired bootstrap, 2,000 resamples over the 3249 matured flights.

| metric | delta | 95 % CI | separable from noise? |
|---|---:|---|---|
| auc | +0.0227 | [+0.0017, +0.0447] | **yes** |
| brier | -0.0002 | [-0.0040, +0.0037] | no — CI straddles 0 |
| logloss | -0.0233 | [-0.0465, -0.0027] | **yes** |
| mae | +1.08 | [+0.7683, +1.4234] | no — CI straddles 0 |

The model is separably better on: auc, logloss. A metric whose CI straddles 0 is a margin this window cannot distinguish from luck — it is reported, not claimed.

## Per day

| date | n | delayed > 15 | model AUC | baseline AUC | model Brier | model MAE | baseline MAE |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-12-17 † | 413 | 0.1550 | 0.6265 | 0.6378 | 0.1355 | 12.5 | 15.8 |
| 2026-12-18 | 467 | 0.2099 | 0.6329 | 0.5948 | 0.1704 | 18.0 | 14.8 |
| 2026-12-19 | 460 | 0.2630 | 0.7130 | 0.6738 | 0.1886 | 27.2 | 17.0 |
| 2026-12-20 | 463 | 0.2678 | 0.5816 | 0.6051 | 0.1980 | 16.9 | 16.0 |
| 2026-12-21 | 472 | 0.2521 | 0.6327 | 0.5875 | 0.1794 | 16.4 | 17.4 |
| 2026-12-22 | 465 | 0.2602 | 0.6692 | 0.6748 | 0.1795 | 16.3 | 16.4 |
| 2026-12-23 | 468 | 0.1346 | 0.6958 | 0.6490 | 0.1177 | 11.7 | 14.2 |
| 2026-12-24 *† | 41 | 0.3902 | 0.4075 | 0.4813 | 0.3013 | 18.2 | 17.6 |

`*` = thin day (< 100 flights — AUC standard error is large, treat as noise). `†` = partial day (the rolling window starts and ends part-way through a day).

## By forecast horizon (minutes between the last score and the **scheduled** departure)

| horizon | n | delayed > 15 | model AUC | baseline AUC | model MAE |
|---|---:|---:|---:|---:|---:|
| after STD | 108 | 0.6759 | 0.6732 | 0.6207 | 52.8 |
| < 30 min | 270 | 0.1704 | 0.5270 | 0.5657 | 16.7 |
| 30–120 min | 920 | 0.2283 | 0.6439 | 0.5987 | 15.6 |
| 2–12 h | 1919 | 0.2064 | 0.6656 | 0.6437 | 15.9 |
| > 12 h * | 32 | 0.0312 | 0.5484 | 0.5806 | 8.0 |

`*` = thin bucket (< 100 flights — AUC standard error is large, treat as noise). The horizon is measured against the *timetable*, not the actual departure: `actual_ts - scored_at` would be a function of the delay itself (a flight is only ever scored 6 h before it leaves because it left 6 h late), so bucketing on it would stratify by the outcome. `after STD` = the last score was written after the scheduled time, i.e. the flight was already visibly running late.

## Calibration on live data (10 equal-width probability bins)

| bin | n | pred_mean | obs_rate |
|---|---:|---:|---:|
| 0.0-0.1 | 344 | 0.070 | 0.116 |
| 0.1-0.2 | 739 | 0.151 | 0.160 |
| 0.2-0.3 | 851 | 0.250 | 0.187 |
| 0.3-0.4 | 648 | 0.348 | 0.250 |
| 0.4-0.5 | 417 | 0.446 | 0.293 |
| 0.5-0.6 | 168 | 0.545 | 0.405 |
| 0.6-0.7 | 65 | 0.648 | 0.631 |
| 0.7-0.8 * | 16 | 0.737 | 0.938 |
| 0.9-1.0 * | 1 | 0.911 | 1.000 |

`*` = fewer than 30 flights in the bin: the observed rate moves by 1/n per flight, so these points wander a long way on their own.

## Most confident correct calls

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| RA 410 | 2026-12-22 | RNA | KTM | 0.91 | 72.7 | 98 min |
| BR 872 | 2026-12-19 | EVA | TPE | 0.78 | 49.1 | 119 min |
| BR 870 | 2026-12-19 | EVA | TPE | 0.77 | 50.2 | 52 min |
| BR 858 | 2026-12-19 | EVA | TPE | 0.76 | 47.6 | 63 min |
| CI 920 | 2026-12-19 | CAL | TPE | 0.74 | 46.7 | 47 min |

That table is picked *after* the fact — it can only ever contain wins. The honest counterpart: of **all 17 calls published at P ≥ 70%**, 16 were actually more than 15 minutes late (94%).

## Biggest misses

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| QR 815 | 2026-12-24 | QTR | DOH | 0.04 | 5.2 | 26 min |
| QR 815 | 2026-12-21 | QTR | DOH | 0.04 | 4.3 | 61 min |
| EK 381 | 2026-12-23 | UAE | DXB | 0.04 | 0.1 | 41 min |
| LX 139 | 2026-12-18 | SWR | ZRH | 0.79 | 43.1 | 11 min |
| CI 916 | 2026-12-19 | CAL | TPE | 0.70 | 47.0 | 15 min |

## By model version

| model_version | n | AUC | Brier | log loss | MAE (min) | first scored | last scored |
|---|---:|---:|---:|---:|---:|---|---|
| be592e0@2026-12-13T17:42:08+00:00 | 3249 | 0.6454 | 0.1692 | 0.5186 | 17.1 | 2026-12-16T15:32:32+00:00 | 2026-12-23T14:29:44+00:00 |

Live confirmation that a newer model version is actually better takes weeks to accrue at this cron cadence — a version with few matured predictions here is not yet evidence either way.

Model versions in window: {'be592e0@2026-12-13T17:42:08+00:00': 3249}
