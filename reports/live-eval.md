# Live evaluation — predictions vs actuals

Generated 2026-12-17T00:00:50+00:00. Window: flights departed in the last 7 days; per flight, the last prediction written before its actual departure. Matured predictions: **3060**.

Dates 2026-12-10..2026-12-17; observed P(delay > 15) = 0.2268; median lead time between last score and departure = 450.0 min.

| predictor | AUC | Brier | log loss | MAE (min) |
|---|---|---|---|---|
| model | 0.66 | 0.1733 | 0.5263 | 16.627 |
| baseline_airline_hour | 0.6136 | 0.171 | 0.5342 | 16.179 |
| naive_rate | 0.5 | 0.1754 | 0.5354 | 13.978 |

Coverage: **3060 of 3109** departures in the window (98.4%) carry a prediction written before they left; the rest were never scored in time and are excluded. They are not a random sample — a flight the cron misses is usually one that departed shortly after being scheduled — so the observed late rate above is the rate among *scored* flights, a little higher than the airport's.

## Model minus airline × hour baseline

Paired bootstrap, 2,000 resamples over the 3060 matured flights.

| metric | delta | 95 % CI | separable from noise? |
|---|---:|---|---|
| auc | +0.0464 | [+0.0242, +0.0687] | **yes** |
| brier | +0.0023 | [-0.0023, +0.0066] | no — CI straddles 0 |
| logloss | -0.0079 | [-0.0275, +0.0084] | no — CI straddles 0 |
| mae | +0.45 | [+0.1720, +0.7043] | no — CI straddles 0 |

The model is separably better on: auc. A metric whose CI straddles 0 is a margin this window cannot distinguish from luck — it is reported, not claimed.

## Per day

| date | n | delayed > 15 | model AUC | baseline AUC | model Brier | model MAE | baseline MAE |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-12-10 † | 376 | 0.2500 | 0.6078 | 0.6242 | 0.1992 | 20.0 | 17.0 |
| 2026-12-11 | 446 | 0.3386 | 0.6392 | 0.5853 | 0.2244 | 22.5 | 20.3 |
| 2026-12-12 | 438 | 0.1781 | 0.7081 | 0.6601 | 0.1428 | 13.8 | 15.3 |
| 2026-12-13 | 449 | 0.3163 | 0.6427 | 0.6595 | 0.2080 | 19.7 | 17.4 |
| 2026-12-14 | 446 | 0.1861 | 0.5778 | 0.5514 | 0.1678 | 16.4 | 15.1 |
| 2026-12-15 | 430 | 0.1488 | 0.6104 | 0.6072 | 0.1274 | 11.7 | 13.7 |
| 2026-12-16 | 438 | 0.1712 | 0.5814 | 0.6361 | 0.1457 | 13.0 | 14.6 |
| 2026-12-17 *† | 37 | 0.1892 | 0.6048 | 0.5429 | 0.1582 | 10.8 | 13.3 |

`*` = thin day (< 100 flights — AUC standard error is large, treat as noise). `†` = partial day (the rolling window starts and ends part-way through a day).

## By forecast horizon (minutes between the last score and the **scheduled** departure)

| horizon | n | delayed > 15 | model AUC | baseline AUC | model MAE |
|---|---:|---:|---:|---:|---:|
| after STD * | 32 | 0.5625 | 0.6190 | 0.5893 | 54.5 |
| < 30 min * | 96 | 0.2292 | 0.7217 | 0.6622 | 18.6 |
| 30–120 min | 325 | 0.2031 | 0.6843 | 0.6223 | 14.6 |
| 2–12 h | 1832 | 0.2505 | 0.6409 | 0.6098 | 17.9 |
| > 12 h | 775 | 0.1665 | 0.6409 | 0.6132 | 12.6 |

`*` = thin bucket (< 100 flights — AUC standard error is large, treat as noise). The horizon is measured against the *timetable*, not the actual departure: `actual_ts - scored_at` would be a function of the delay itself (a flight is only ever scored 6 h before it leaves because it left 6 h late), so bucketing on it would stratify by the outcome. `after STD` = the last score was written after the scheduled time, i.e. the flight was already visibly running late.

## Calibration on live data (10 equal-width probability bins)

| bin | n | pred_mean | obs_rate |
|---|---:|---:|---:|
| 0.0-0.1 | 232 | 0.071 | 0.103 |
| 0.1-0.2 | 657 | 0.153 | 0.131 |
| 0.2-0.3 | 693 | 0.249 | 0.186 |
| 0.3-0.4 | 652 | 0.347 | 0.235 |
| 0.4-0.5 | 462 | 0.444 | 0.297 |
| 0.5-0.6 | 259 | 0.541 | 0.413 |
| 0.6-0.7 | 79 | 0.637 | 0.557 |
| 0.7-0.8 * | 21 | 0.752 | 0.429 |
| 0.8-0.9 * | 5 | 0.834 | 1.000 |

`*` = fewer than 30 flights in the bin: the observed rate moves by 1/n per flight, so these points wander a long way on their own.

## Most confident correct calls

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| RA 410 | 2026-12-15 | RNA | KTM | 0.86 | 68.8 | 111 min |
| VJ 877 | 2026-12-11 | VJC | SGN | 0.85 | 51.8 | 58 min |
| JX 236 | 2026-12-11 | SJX | TPE | 0.83 | 45.8 | 56 min |
| LX 139 | 2026-12-13 | SWR | ZRH | 0.82 | 34.4 | 22 min |
| VJ 877 | 2026-12-13 | VJC | SGN | 0.81 | 43.4 | 152 min |

That table is picked *after* the fact — it can only ever contain wins. The honest counterpart: of **all 27 calls published at P ≥ 70%**, 14 were actually more than 15 minutes late (52%).

## Biggest misses

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| UO 854 | 2026-12-16 | HKE | NRT | 0.04 | -5.6 | 66 min |
| TW 640 | 2026-12-15 | TWB | PUS | 0.05 | 0.7 | 29 min |
| CA 118 | 2026-12-15 | CCA | PEK | 0.05 | 5.4 | 27 min |
| LX 139 | 2026-12-10 | SWR | ZRH | 0.80 | 32.5 | 7 min |
| QF 128 | 2026-12-13 | QFA | SYD | 0.79 | 37.6 | 15 min |

## By model version

| model_version | n | AUC | Brier | log loss | MAE (min) | first scored | last scored |
|---|---:|---:|---:|---:|---:|---|---|
| be592e0@2026-12-13T17:42:08+00:00 | 1291 | 0.5967 | 0.1456 | 0.4648 | 13.6 | 2026-12-13T23:56:56+00:00 | 2026-12-16T15:32:32+00:00 |
| e2c2178@2026-11-22T11:25:36+00:00 | 1769 | 0.6603 | 0.1934 | 0.5713 | 18.8 | 2026-12-09T14:09:58+00:00 | 2026-12-13T08:01:55+00:00 |

Live confirmation that a newer model version is actually better takes weeks to accrue at this cron cadence — a version with few matured predictions here is not yet evidence either way.

Model versions in window: {'be592e0@2026-12-13T17:42:08+00:00': 1291, 'e2c2178@2026-11-22T11:25:36+00:00': 1769}
