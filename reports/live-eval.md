# Live evaluation — predictions vs actuals

Generated 2026-12-27T22:12:34+00:00. Window: flights departed in the last 7 days; per flight, the last prediction written before its actual departure. Matured predictions: **3279**.

Dates 2026-12-21..2026-12-28; observed P(delay > 15) = 0.197; median lead time between last score and departure = 196.0 min.

| predictor | AUC | Brier | log loss | MAE (min) |
|---|---|---|---|---|
| model | 0.6278 | 0.1603 | 0.4984 | 15.438 |
| baseline_airline_hour | 0.6064 | 0.1591 | 0.5185 | 15.723 |
| naive_rate | 0.5 | 0.1582 | 0.4962 | 13.106 |

Coverage: **3279 of 3325** departures in the window (98.6%) carry a prediction written before they left; the rest were never scored in time and are excluded. They are not a random sample — a flight the cron misses is usually one that departed shortly after being scheduled — so the observed late rate above is the rate among *scored* flights, a little higher than the airport's.

## Model minus airline × hour baseline

Paired bootstrap, 2,000 resamples over the 3279 matured flights.

| metric | delta | 95 % CI | separable from noise? |
|---|---:|---|---|
| auc | +0.0214 | [+0.0015, +0.0420] | **yes** |
| brier | +0.0012 | [-0.0023, +0.0047] | no — CI straddles 0 |
| logloss | -0.0201 | [-0.0438, -0.0010] | **yes** |
| mae | -0.28 | [-0.5300, -0.0405] | **yes** |

The model is separably better on: auc, logloss, mae. A metric whose CI straddles 0 is a margin this window cannot distinguish from luck — it is reported, not claimed.

## Per day

| date | n | delayed > 15 | model AUC | baseline AUC | model Brier | model MAE | baseline MAE |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-12-21 † | 427 | 0.2506 | 0.6476 | 0.5863 | 0.1763 | 16.6 | 17.5 |
| 2026-12-22 | 465 | 0.2602 | 0.6692 | 0.6766 | 0.1795 | 16.3 | 16.2 |
| 2026-12-23 | 468 | 0.1346 | 0.6958 | 0.6495 | 0.1177 | 11.7 | 13.9 |
| 2026-12-24 | 467 | 0.1927 | 0.6126 | 0.6433 | 0.1660 | 15.7 | 14.2 |
| 2026-12-25 | 477 | 0.1468 | 0.6015 | 0.5537 | 0.1388 | 13.2 | 15.0 |
| 2026-12-26 | 472 | 0.2225 | 0.5994 | 0.5754 | 0.1694 | 15.3 | 16.9 |
| 2026-12-27 | 469 | 0.1770 | 0.5650 | 0.5435 | 0.1772 | 19.7 | 16.7 |
| 2026-12-28 *† | 34 | 0.2059 | 0.7196 | 0.5159 | 0.1511 | 11.2 | 13.2 |

`*` = thin day (< 100 flights — AUC standard error is large, treat as noise). `†` = partial day (the rolling window starts and ends part-way through a day).

## By forecast horizon (minutes between the last score and the **scheduled** departure)

| horizon | n | delayed > 15 | model AUC | baseline AUC | model MAE |
|---|---:|---:|---:|---:|---:|
| after STD * | 94 | 0.6489 | 0.6962 | 0.5666 | 36.6 |
| < 30 min | 248 | 0.1573 | 0.6657 | 0.5995 | 16.9 |
| 30–120 min | 799 | 0.1977 | 0.6099 | 0.5595 | 15.0 |
| 2–12 h | 2101 | 0.1842 | 0.6362 | 0.6302 | 14.6 |
| > 12 h * | 37 | 0.0270 | 0.4722 | 0.5833 | 9.8 |

`*` = thin bucket (< 100 flights — AUC standard error is large, treat as noise). The horizon is measured against the *timetable*, not the actual departure: `actual_ts - scored_at` would be a function of the delay itself (a flight is only ever scored 6 h before it leaves because it left 6 h late), so bucketing on it would stratify by the outcome. `after STD` = the last score was written after the scheduled time, i.e. the flight was already visibly running late.

## Calibration on live data (10 equal-width probability bins)

| bin | n | pred_mean | obs_rate |
|---|---:|---:|---:|
| 0.0-0.1 | 355 | 0.071 | 0.107 |
| 0.1-0.2 | 791 | 0.151 | 0.143 |
| 0.2-0.3 | 940 | 0.248 | 0.177 |
| 0.3-0.4 | 686 | 0.347 | 0.243 |
| 0.4-0.5 | 307 | 0.441 | 0.261 |
| 0.5-0.6 | 123 | 0.543 | 0.293 |
| 0.6-0.7 | 62 | 0.649 | 0.581 |
| 0.7-0.8 * | 14 | 0.718 | 0.643 |
| 0.9-1.0 * | 1 | 0.911 | 1.000 |

`*` = fewer than 30 flights in the bin: the observed rate moves by 1/n per flight, so these points wander a long way on their own.

## Most confident correct calls

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| RA 410 | 2026-12-22 | RNA | KTM | 0.91 | 72.7 | 98 min |
| LX 139 | 2026-12-21 | SWR | ZRH | 0.74 | 31.3 | 21 min |
| BR 872 | 2026-12-27 | EVA | TPE | 0.72 | 31.5 | 24 min |
| VJ 985 | 2026-12-26 | VJC | PQC | 0.72 | 33.2 | 124 min |
| CI 920 | 2026-12-24 | CAL | TPE | 0.71 | 35.5 | 47 min |

That table is picked *after* the fact — it can only ever contain wins. The honest counterpart: of **all 15 calls published at P ≥ 70%**, 10 were actually more than 15 minutes late (67%).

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
| af094b7@2026-12-27T10:17:08+00:00 * | 56 | 0.8743 | 0.1767 | 0.5164 | 13.2 | 2026-12-27T13:45:00+00:00 | 2026-12-27T13:45:00+00:00 |
| be592e0@2026-12-13T17:42:08+00:00 | 3223 | 0.6250 | 0.1601 | 0.4981 | 15.5 | 2026-12-20T15:56:47+00:00 | 2026-12-27T06:09:41+00:00 |

`*` = thin (< 100 flights — AUC standard error is large, treat as noise). Live confirmation that a newer model version is actually better takes weeks to accrue at this cron cadence — a version with few matured predictions here is not yet evidence either way.

Model versions in window: {'af094b7@2026-12-27T10:17:08+00:00': 56, 'be592e0@2026-12-13T17:42:08+00:00': 3223}
