# Live evaluation — predictions vs actuals

Generated 2026-12-25T22:50:14+00:00. Window: flights departed in the last 7 days; per flight, the last prediction written before its actual departure. Matured predictions: **3272**.

Dates 2026-12-19..2026-12-26; observed P(delay > 15) = 0.2188; median lead time between last score and departure = 174.1 min.

| predictor | AUC | Brier | log loss | MAE (min) |
|---|---|---|---|---|
| model | 0.641 | 0.1683 | 0.517 | 16.786 |
| baseline_airline_hour | 0.6212 | 0.1681 | 0.5388 | 15.88 |
| naive_rate | 0.5 | 0.1709 | 0.5254 | 13.701 |

Coverage: **3272 of 3314** departures in the window (98.7%) carry a prediction written before they left; the rest were never scored in time and are excluded. They are not a random sample — a flight the cron misses is usually one that departed shortly after being scheduled — so the observed late rate above is the rate among *scored* flights, a little higher than the airport's.

## Model minus airline × hour baseline

Paired bootstrap, 2,000 resamples over the 3272 matured flights.

| metric | delta | 95 % CI | separable from noise? |
|---|---:|---|---|
| auc | +0.0198 | [-0.0008, +0.0398] | no — CI straddles 0 |
| brier | +0.0002 | [-0.0036, +0.0040] | no — CI straddles 0 |
| logloss | -0.0218 | [-0.0454, -0.0010] | **yes** |
| mae | +0.91 | [+0.5918, +1.2153] | no — CI straddles 0 |

The model is separably better on: logloss. A metric whose CI straddles 0 is a margin this window cannot distinguish from luck — it is reported, not claimed.

## Per day

| date | n | delayed > 15 | model AUC | baseline AUC | model Brier | model MAE | baseline MAE |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-12-19 † | 419 | 0.2649 | 0.7388 | 0.6820 | 0.1884 | 28.8 | 17.6 |
| 2026-12-20 | 463 | 0.2678 | 0.5816 | 0.6051 | 0.1980 | 16.9 | 16.0 |
| 2026-12-21 | 472 | 0.2521 | 0.6327 | 0.5875 | 0.1794 | 16.4 | 17.4 |
| 2026-12-22 | 465 | 0.2602 | 0.6692 | 0.6748 | 0.1795 | 16.3 | 16.4 |
| 2026-12-23 | 468 | 0.1346 | 0.6958 | 0.6490 | 0.1177 | 11.7 | 14.2 |
| 2026-12-24 | 467 | 0.1927 | 0.6126 | 0.6408 | 0.1660 | 15.7 | 14.5 |
| 2026-12-25 | 477 | 0.1468 | 0.6015 | 0.5519 | 0.1388 | 13.2 | 15.3 |
| 2026-12-26 *† | 41 | 0.4390 | 0.5386 | 0.5918 | 0.3222 | 15.5 | 15.1 |

`*` = thin day (< 100 flights — AUC standard error is large, treat as noise). `†` = partial day (the rolling window starts and ends part-way through a day).

## By forecast horizon (minutes between the last score and the **scheduled** departure)

| horizon | n | delayed > 15 | model AUC | baseline AUC | model MAE |
|---|---:|---:|---:|---:|---:|
| after STD | 110 | 0.6636 | 0.6416 | 0.5518 | 49.5 |
| < 30 min | 277 | 0.1588 | 0.5895 | 0.5785 | 17.2 |
| 30–120 min | 875 | 0.2320 | 0.6261 | 0.5930 | 15.9 |
| 2–12 h | 1975 | 0.2000 | 0.6637 | 0.6507 | 15.4 |
| > 12 h * | 35 | 0.0286 | 0.4706 | 0.4706 | 9.8 |

`*` = thin bucket (< 100 flights — AUC standard error is large, treat as noise). The horizon is measured against the *timetable*, not the actual departure: `actual_ts - scored_at` would be a function of the delay itself (a flight is only ever scored 6 h before it leaves because it left 6 h late), so bucketing on it would stratify by the outcome. `after STD` = the last score was written after the scheduled time, i.e. the flight was already visibly running late.

## Calibration on live data (10 equal-width probability bins)

| bin | n | pred_mean | obs_rate |
|---|---:|---:|---:|
| 0.0-0.1 | 300 | 0.070 | 0.110 |
| 0.1-0.2 | 724 | 0.150 | 0.160 |
| 0.2-0.3 | 869 | 0.250 | 0.178 |
| 0.3-0.4 | 704 | 0.349 | 0.244 |
| 0.4-0.5 | 424 | 0.444 | 0.269 |
| 0.5-0.6 | 165 | 0.542 | 0.394 |
| 0.6-0.7 | 67 | 0.650 | 0.657 |
| 0.7-0.8 * | 18 | 0.731 | 0.889 |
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

That table is picked *after* the fact — it can only ever contain wins. The honest counterpart: of **all 19 calls published at P ≥ 70%**, 17 were actually more than 15 minutes late (90%).

## Biggest misses

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| QR 815 | 2026-12-24 | QTR | DOH | 0.04 | 5.2 | 26 min |
| MU 726 | 2026-12-25 | CES | PVG | 0.04 | 0.4 | 304 min |
| QR 815 | 2026-12-21 | QTR | DOH | 0.04 | 4.3 | 61 min |
| JX 236 | 2026-12-24 | SJX | TPE | 0.76 | 42.3 | 6 min |
| CI 924 | 2026-12-24 | CAL | TPE | 0.71 | 35.1 | 3 min |

## By model version

| model_version | n | AUC | Brier | log loss | MAE (min) | first scored | last scored |
|---|---:|---:|---:|---:|---:|---|---|
| be592e0@2026-12-13T17:42:08+00:00 | 3272 | 0.6410 | 0.1683 | 0.5170 | 16.8 | 2026-12-18T20:13:10+00:00 | 2026-12-25T14:23:43+00:00 |

Live confirmation that a newer model version is actually better takes weeks to accrue at this cron cadence — a version with few matured predictions here is not yet evidence either way.

Model versions in window: {'be592e0@2026-12-13T17:42:08+00:00': 3272}
