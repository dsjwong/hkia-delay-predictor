# Live evaluation — predictions vs actuals

Generated 2026-12-17T22:00:55+00:00. Window: flights departed in the last 7 days; per flight, the last prediction written before its actual departure. Matured predictions: **3098**.

Dates 2026-12-11..2026-12-18; observed P(delay > 15) = 0.2134; median lead time between last score and departure = 368.0 min.

| predictor | AUC | Brier | log loss | MAE (min) |
|---|---|---|---|---|
| model | 0.6646 | 0.1646 | 0.5064 | 15.59 |
| baseline_airline_hour | 0.6139 | 0.1648 | 0.5199 | 15.951 |
| naive_rate | 0.5 | 0.1678 | 0.5184 | 13.461 |

Coverage: **3098 of 3136** departures in the window (98.8%) carry a prediction written before they left; the rest were never scored in time and are excluded. They are not a random sample — a flight the cron misses is usually one that departed shortly after being scheduled — so the observed late rate above is the rate among *scored* flights, a little higher than the airport's.

## Model minus airline × hour baseline

Paired bootstrap, 2,000 resamples over the 3098 matured flights.

| metric | delta | 95 % CI | separable from noise? |
|---|---:|---|---|
| auc | +0.0507 | [+0.0268, +0.0754] | **yes** |
| brier | -0.0002 | [-0.0046, +0.0041] | no — CI straddles 0 |
| logloss | -0.0135 | [-0.0327, +0.0030] | no — CI straddles 0 |
| mae | -0.36 | [-0.6204, -0.0958] | **yes** |

The model is separably better on: auc, mae. A metric whose CI straddles 0 is a margin this window cannot distinguish from luck — it is reported, not claimed.

## Per day

| date | n | delayed > 15 | model AUC | baseline AUC | model Brier | model MAE | baseline MAE |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-12-11 † | 408 | 0.3505 | 0.6312 | 0.5684 | 0.2308 | 23.1 | 20.8 |
| 2026-12-12 | 438 | 0.1781 | 0.7081 | 0.6601 | 0.1428 | 13.8 | 15.3 |
| 2026-12-13 | 449 | 0.3163 | 0.6427 | 0.6595 | 0.2080 | 19.7 | 17.4 |
| 2026-12-14 | 446 | 0.1861 | 0.5778 | 0.5514 | 0.1678 | 16.4 | 15.1 |
| 2026-12-15 | 430 | 0.1488 | 0.6104 | 0.6072 | 0.1274 | 11.7 | 13.7 |
| 2026-12-16 | 438 | 0.1712 | 0.5814 | 0.6361 | 0.1457 | 13.0 | 14.6 |
| 2026-12-17 | 450 | 0.1578 | 0.6097 | 0.6159 | 0.1373 | 12.4 | 15.6 |
| 2026-12-18 *† | 39 | 0.1282 | 0.4294 | 0.6471 | 0.1217 | 9.0 | 9.4 |

`*` = thin day (< 100 flights — AUC standard error is large, treat as noise). `†` = partial day (the rolling window starts and ends part-way through a day).

## By forecast horizon (minutes between the last score and the **scheduled** departure)

| horizon | n | delayed > 15 | model AUC | baseline AUC | model MAE |
|---|---:|---:|---:|---:|---:|
| after STD * | 39 | 0.6154 | 0.5833 | 0.6361 | 56.2 |
| < 30 min | 112 | 0.2054 | 0.6634 | 0.6060 | 16.6 |
| 30–120 min | 415 | 0.1904 | 0.6822 | 0.6400 | 13.2 |
| 2–12 h | 1841 | 0.2303 | 0.6639 | 0.6134 | 16.5 |
| > 12 h | 691 | 0.1606 | 0.6183 | 0.5890 | 12.3 |

`*` = thin bucket (< 100 flights — AUC standard error is large, treat as noise). The horizon is measured against the *timetable*, not the actual departure: `actual_ts - scored_at` would be a function of the delay itself (a flight is only ever scored 6 h before it leaves because it left 6 h late), so bucketing on it would stratify by the outcome. `after STD` = the last score was written after the scheduled time, i.e. the flight was already visibly running late.

## Calibration on live data (10 equal-width probability bins)

| bin | n | pred_mean | obs_rate |
|---|---:|---:|---:|
| 0.0-0.1 | 297 | 0.071 | 0.098 |
| 0.1-0.2 | 729 | 0.153 | 0.126 |
| 0.2-0.3 | 744 | 0.248 | 0.187 |
| 0.3-0.4 | 599 | 0.346 | 0.209 |
| 0.4-0.5 | 395 | 0.443 | 0.311 |
| 0.5-0.6 | 241 | 0.542 | 0.407 |
| 0.6-0.7 | 71 | 0.635 | 0.577 |
| 0.7-0.8 * | 17 | 0.751 | 0.529 |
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

That table is picked *after* the fact — it can only ever contain wins. The honest counterpart: of **all 22 calls published at P ≥ 70%**, 14 were actually more than 15 minutes late (64%).

## Biggest misses

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| UO 854 | 2026-12-16 | HKE | NRT | 0.04 | -5.6 | 66 min |
| TW 640 | 2026-12-15 | TWB | PUS | 0.05 | 0.7 | 29 min |
| CA 118 | 2026-12-15 | CCA | PEK | 0.05 | 5.4 | 27 min |
| QF 128 | 2026-12-13 | QFA | SYD | 0.79 | 37.6 | 15 min |
| LX 139 | 2026-12-11 | SWR | ZRH | 0.77 | 29.8 | 10 min |

## By model version

| model_version | n | AUC | Brier | log loss | MAE (min) | first scored | last scored |
|---|---:|---:|---:|---:|---:|---|---|
| be592e0@2026-12-13T17:42:08+00:00 | 1743 | 0.6014 | 0.1427 | 0.4570 | 13.2 | 2026-12-13T23:56:56+00:00 | 2026-12-17T15:39:54+00:00 |
| e2c2178@2026-11-22T11:25:36+00:00 | 1355 | 0.6734 | 0.1929 | 0.5699 | 18.6 | 2026-12-10T21:06:50+00:00 | 2026-12-13T08:01:55+00:00 |

Live confirmation that a newer model version is actually better takes weeks to accrue at this cron cadence — a version with few matured predictions here is not yet evidence either way.

Model versions in window: {'be592e0@2026-12-13T17:42:08+00:00': 1743, 'e2c2178@2026-11-22T11:25:36+00:00': 1355}
