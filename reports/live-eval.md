# Live evaluation — predictions vs actuals

Generated 2026-12-24T22:49:39+00:00. Window: flights departed in the last 7 days; per flight, the last prediction written before its actual departure. Matured predictions: **3264**.

Dates 2026-12-18..2026-12-25; observed P(delay > 15) = 0.2252; median lead time between last score and departure = 169.0 min.

| predictor | AUC | Brier | log loss | MAE (min) |
|---|---|---|---|---|
| model | 0.6459 | 0.1712 | 0.5232 | 17.425 |
| baseline_airline_hour | 0.6289 | 0.1697 | 0.5422 | 15.787 |
| naive_rate | 0.5 | 0.1745 | 0.5334 | 13.865 |

Coverage: **3264 of 3305** departures in the window (98.8%) carry a prediction written before they left; the rest were never scored in time and are excluded. They are not a random sample — a flight the cron misses is usually one that departed shortly after being scheduled — so the observed late rate above is the rate among *scored* flights, a little higher than the airport's.

## Model minus airline × hour baseline

Paired bootstrap, 2,000 resamples over the 3264 matured flights.

| metric | delta | 95 % CI | separable from noise? |
|---|---:|---|---|
| auc | +0.0170 | [-0.0030, +0.0367] | no — CI straddles 0 |
| brier | +0.0015 | [-0.0024, +0.0053] | no — CI straddles 0 |
| logloss | -0.0190 | [-0.0429, +0.0003] | no — CI straddles 0 |
| mae | +1.64 | [+1.3091, +1.9550] | no — CI straddles 0 |

None of the margins clear the noise on this much data yet. A metric whose CI straddles 0 is a margin this window cannot distinguish from luck — it is reported, not claimed.

## Per day

| date | n | delayed > 15 | model AUC | baseline AUC | model Brier | model MAE | baseline MAE |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-12-18 † | 427 | 0.2155 | 0.6330 | 0.5872 | 0.1745 | 18.8 | 15.3 |
| 2026-12-19 | 460 | 0.2630 | 0.7130 | 0.6738 | 0.1886 | 27.2 | 17.0 |
| 2026-12-20 | 463 | 0.2678 | 0.5816 | 0.6051 | 0.1980 | 16.9 | 16.0 |
| 2026-12-21 | 472 | 0.2521 | 0.6327 | 0.5875 | 0.1794 | 16.4 | 17.4 |
| 2026-12-22 | 465 | 0.2602 | 0.6692 | 0.6748 | 0.1795 | 16.3 | 16.4 |
| 2026-12-23 | 468 | 0.1346 | 0.6958 | 0.6490 | 0.1177 | 11.7 | 14.2 |
| 2026-12-24 | 467 | 0.1927 | 0.6126 | 0.6408 | 0.1660 | 15.7 | 14.5 |
| 2026-12-25 *† | 42 | 0.1190 | 0.4270 | 0.3784 | 0.1247 | 10.6 | 12.0 |

`*` = thin day (< 100 flights — AUC standard error is large, treat as noise). `†` = partial day (the rolling window starts and ends part-way through a day).

## By forecast horizon (minutes between the last score and the **scheduled** departure)

| horizon | n | delayed > 15 | model AUC | baseline AUC | model MAE |
|---|---:|---:|---:|---:|---:|
| after STD | 117 | 0.6581 | 0.6640 | 0.5979 | 48.6 |
| < 30 min | 275 | 0.1636 | 0.5541 | 0.5971 | 16.7 |
| 30–120 min | 903 | 0.2370 | 0.6400 | 0.5936 | 16.1 |
| 2–12 h | 1934 | 0.2058 | 0.6697 | 0.6581 | 16.4 |
| > 12 h * | 35 | 0.0286 | 0.4706 | 0.4706 | 9.8 |

`*` = thin bucket (< 100 flights — AUC standard error is large, treat as noise). The horizon is measured against the *timetable*, not the actual departure: `actual_ts - scored_at` would be a function of the delay itself (a flight is only ever scored 6 h before it leaves because it left 6 h late), so bucketing on it would stratify by the outcome. `after STD` = the last score was written after the scheduled time, i.e. the flight was already visibly running late.

## Calibration on live data (10 equal-width probability bins)

| bin | n | pred_mean | obs_rate |
|---|---:|---:|---:|
| 0.0-0.1 | 310 | 0.070 | 0.113 |
| 0.1-0.2 | 713 | 0.151 | 0.160 |
| 0.2-0.3 | 829 | 0.250 | 0.182 |
| 0.3-0.4 | 681 | 0.349 | 0.253 |
| 0.4-0.5 | 453 | 0.445 | 0.283 |
| 0.5-0.6 | 185 | 0.544 | 0.400 |
| 0.6-0.7 | 72 | 0.649 | 0.597 |
| 0.7-0.8 * | 20 | 0.734 | 0.850 |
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

That table is picked *after* the fact — it can only ever contain wins. The honest counterpart: of **all 21 calls published at P ≥ 70%**, 18 were actually more than 15 minutes late (86%).

## Biggest misses

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| QR 815 | 2026-12-24 | QTR | DOH | 0.04 | 5.2 | 26 min |
| QR 815 | 2026-12-21 | QTR | DOH | 0.04 | 4.3 | 61 min |
| EK 381 | 2026-12-23 | UAE | DXB | 0.04 | 0.1 | 41 min |
| LX 139 | 2026-12-18 | SWR | ZRH | 0.79 | 43.1 | 11 min |
| JX 236 | 2026-12-24 | SJX | TPE | 0.76 | 42.3 | 6 min |

## By model version

| model_version | n | AUC | Brier | log loss | MAE (min) | first scored | last scored |
|---|---:|---:|---:|---:|---:|---|---|
| be592e0@2026-12-13T17:42:08+00:00 | 3264 | 0.6459 | 0.1712 | 0.5232 | 17.4 | 2026-12-17T20:06:49+00:00 | 2026-12-24T14:30:25+00:00 |

Live confirmation that a newer model version is actually better takes weeks to accrue at this cron cadence — a version with few matured predictions here is not yet evidence either way.

Model versions in window: {'be592e0@2026-12-13T17:42:08+00:00': 3264}
