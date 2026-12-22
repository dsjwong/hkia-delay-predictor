# Live evaluation — predictions vs actuals

Generated 2026-12-22T23:00:48+00:00. Window: flights departed in the last 7 days; per flight, the last prediction written before its actual departure. Matured predictions: **3218**.

Dates 2026-12-16..2026-12-23; observed P(delay > 15) = 0.2247; median lead time between last score and departure = 169.6 min.

| predictor | AUC | Brier | log loss | MAE (min) |
|---|---|---|---|---|
| model | 0.6408 | 0.1703 | 0.5209 | 17.15 |
| baseline_airline_hour | 0.6285 | 0.169 | 0.537 | 15.975 |
| naive_rate | 0.5 | 0.1742 | 0.5328 | 13.855 |

Coverage: **3218 of 3256** departures in the window (98.8%) carry a prediction written before they left; the rest were never scored in time and are excluded. They are not a random sample — a flight the cron misses is usually one that departed shortly after being scheduled — so the observed late rate above is the rate among *scored* flights, a little higher than the airport's.

## Model minus airline × hour baseline

Paired bootstrap, 2,000 resamples over the 3218 matured flights.

| metric | delta | 95 % CI | separable from noise? |
|---|---:|---|---|
| auc | +0.0123 | [-0.0083, +0.0321] | no — CI straddles 0 |
| brier | +0.0013 | [-0.0026, +0.0050] | no — CI straddles 0 |
| logloss | -0.0161 | [-0.0374, +0.0027] | no — CI straddles 0 |
| mae | +1.18 | [+0.8429, +1.5162] | no — CI straddles 0 |

None of the margins clear the noise on this much data yet. A metric whose CI straddles 0 is a margin this window cannot distinguish from luck — it is reported, not claimed.

## Per day

| date | n | delayed > 15 | model AUC | baseline AUC | model Brier | model MAE | baseline MAE |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-12-16 † | 400 | 0.1600 | 0.5975 | 0.6775 | 0.1388 | 12.9 | 14.8 |
| 2026-12-17 | 450 | 0.1578 | 0.6097 | 0.6159 | 0.1373 | 12.4 | 15.6 |
| 2026-12-18 | 467 | 0.2099 | 0.6329 | 0.5948 | 0.1704 | 18.0 | 14.8 |
| 2026-12-19 | 460 | 0.2630 | 0.7130 | 0.6738 | 0.1886 | 27.2 | 17.0 |
| 2026-12-20 | 463 | 0.2678 | 0.5816 | 0.6051 | 0.1980 | 16.9 | 16.0 |
| 2026-12-21 | 472 | 0.2521 | 0.6327 | 0.5875 | 0.1794 | 16.4 | 17.4 |
| 2026-12-22 | 465 | 0.2602 | 0.6692 | 0.6748 | 0.1795 | 16.3 | 16.4 |
| 2026-12-23 *† | 41 | 0.1220 | 0.6000 | 0.3806 | 0.1074 | 10.9 | 12.7 |

`*` = thin day (< 100 flights — AUC standard error is large, treat as noise). `†` = partial day (the rolling window starts and ends part-way through a day).

## By forecast horizon (minutes between the last score and the **scheduled** departure)

| horizon | n | delayed > 15 | model AUC | baseline AUC | model MAE |
|---|---:|---:|---:|---:|---:|
| after STD * | 99 | 0.6970 | 0.6275 | 0.6181 | 56.4 |
| < 30 min | 253 | 0.1858 | 0.4954 | 0.5727 | 18.2 |
| 30–120 min | 889 | 0.2328 | 0.6461 | 0.6106 | 15.9 |
| 2–12 h | 1798 | 0.2080 | 0.6665 | 0.6431 | 16.2 |
| > 12 h | 179 | 0.1453 | 0.6829 | 0.7464 | 9.1 |

`*` = thin bucket (< 100 flights — AUC standard error is large, treat as noise). The horizon is measured against the *timetable*, not the actual departure: `actual_ts - scored_at` would be a function of the delay itself (a flight is only ever scored 6 h before it leaves because it left 6 h late), so bucketing on it would stratify by the outcome. `after STD` = the last score was written after the scheduled time, i.e. the flight was already visibly running late.

## Calibration on live data (10 equal-width probability bins)

| bin | n | pred_mean | obs_rate |
|---|---:|---:|---:|
| 0.0-0.1 | 347 | 0.070 | 0.112 |
| 0.1-0.2 | 754 | 0.152 | 0.166 |
| 0.2-0.3 | 813 | 0.249 | 0.196 |
| 0.3-0.4 | 636 | 0.348 | 0.237 |
| 0.4-0.5 | 418 | 0.446 | 0.297 |
| 0.5-0.6 | 171 | 0.545 | 0.404 |
| 0.6-0.7 | 61 | 0.648 | 0.656 |
| 0.7-0.8 * | 17 | 0.737 | 0.882 |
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

That table is picked *after* the fact — it can only ever contain wins. The honest counterpart: of **all 18 calls published at P ≥ 70%**, 16 were actually more than 15 minutes late (89%).

## Biggest misses

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| QR 815 | 2026-12-21 | QTR | DOH | 0.04 | 4.3 | 61 min |
| EK 381 | 2026-12-23 | UAE | DXB | 0.04 | 0.1 | 41 min |
| UO 704 | 2026-12-20 | HKE | BKK | 0.05 | 1.4 | 39 min |
| LX 139 | 2026-12-18 | SWR | ZRH | 0.79 | 43.1 | 11 min |
| LX 139 | 2026-12-16 | SWR | ZRH | 0.73 | 27.1 | 9 min |

## By model version

| model_version | n | AUC | Brier | log loss | MAE (min) | first scored | last scored |
|---|---:|---:|---:|---:|---:|---|---|
| be592e0@2026-12-13T17:42:08+00:00 | 3218 | 0.6408 | 0.1703 | 0.5209 | 17.1 | 2026-12-15T09:03:01+00:00 | 2026-12-22T14:42:22+00:00 |

Live confirmation that a newer model version is actually better takes weeks to accrue at this cron cadence — a version with few matured predictions here is not yet evidence either way.

Model versions in window: {'be592e0@2026-12-13T17:42:08+00:00': 3218}
