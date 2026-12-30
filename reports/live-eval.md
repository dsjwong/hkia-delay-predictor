# Live evaluation — predictions vs actuals

Generated 2026-12-30T23:35:35+00:00. Window: flights departed in the last 7 days; per flight, the last prediction written before its actual departure. Matured predictions: **3300**.

Dates 2026-12-24..2026-12-31; observed P(delay > 15) = 0.1882; median lead time between last score and departure = 203.1 min.

| predictor | AUC | Brier | log loss | MAE (min) |
|---|---|---|---|---|
| model | 0.6215 | 0.1549 | 0.4847 | 15.031 |
| baseline_airline_hour | 0.6011 | 0.1555 | 0.5099 | 15.939 |
| naive_rate | 0.5 | 0.1528 | 0.4836 | 12.748 |

Coverage: **3300 of 3346** departures in the window (98.6%) carry a prediction written before they left; the rest were never scored in time and are excluded. They are not a random sample — a flight the cron misses is usually one that departed shortly after being scheduled — so the observed late rate above is the rate among *scored* flights, a little higher than the airport's.

## Model minus airline × hour baseline

Paired bootstrap, 2,000 resamples over the 3300 matured flights.

| metric | delta | 95 % CI | separable from noise? |
|---|---:|---|---|
| auc | +0.0204 | [-0.0030, +0.0425] | no — CI straddles 0 |
| brier | -0.0006 | [-0.0039, +0.0029] | no — CI straddles 0 |
| logloss | -0.0252 | [-0.0473, -0.0063] | **yes** |
| mae | -0.91 | [-1.1476, -0.6732] | **yes** |

The model is separably better on: logloss, mae. A metric whose CI straddles 0 is a margin this window cannot distinguish from luck — it is reported, not claimed.

## Per day

| date | n | delayed > 15 | model AUC | baseline AUC | model Brier | model MAE | baseline MAE |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-12-24 † | 422 | 0.1777 | 0.6649 | 0.6910 | 0.1564 | 15.5 | 14.0 |
| 2026-12-25 | 477 | 0.1468 | 0.6015 | 0.5537 | 0.1388 | 13.2 | 15.0 |
| 2026-12-26 | 472 | 0.2225 | 0.5994 | 0.5754 | 0.1694 | 15.3 | 16.9 |
| 2026-12-27 | 470 | 0.1766 | 0.5635 | 0.5317 | 0.1778 | 20.4 | 17.4 |
| 2026-12-28 | 481 | 0.2640 | 0.6429 | 0.5949 | 0.1844 | 18.6 | 19.1 |
| 2026-12-29 | 467 | 0.1478 | 0.7083 | 0.6679 | 0.1189 | 10.8 | 14.1 |
| 2026-12-30 | 470 | 0.1745 | 0.6806 | 0.6543 | 0.1336 | 11.7 | 15.1 |
| 2026-12-31 *† | 41 | 0.2439 | 0.5419 | 0.4903 | 0.2046 | 12.1 | 12.7 |

`*` = thin day (< 100 flights — AUC standard error is large, treat as noise). `†` = partial day (the rolling window starts and ends part-way through a day).

## By forecast horizon (minutes between the last score and the **scheduled** departure)

| horizon | n | delayed > 15 | model AUC | baseline AUC | model MAE |
|---|---:|---:|---:|---:|---:|
| after STD * | 90 | 0.7000 | 0.7384 | 0.6696 | 45.5 |
| < 30 min | 238 | 0.1765 | 0.7308 | 0.6473 | 17.1 |
| 30–120 min | 758 | 0.1715 | 0.6107 | 0.5788 | 14.4 |
| 2–12 h | 2128 | 0.1758 | 0.6141 | 0.6040 | 13.9 |
| > 12 h * | 86 | 0.1395 | 0.6284 | 0.5619 | 11.0 |

`*` = thin bucket (< 100 flights — AUC standard error is large, treat as noise). The horizon is measured against the *timetable*, not the actual departure: `actual_ts - scored_at` would be a function of the delay itself (a flight is only ever scored 6 h before it leaves because it left 6 h late), so bucketing on it would stratify by the outcome. `after STD` = the last score was written after the scheduled time, i.e. the flight was already visibly running late.

## Calibration on live data (10 equal-width probability bins)

| bin | n | pred_mean | obs_rate |
|---|---:|---:|---:|
| 0.0-0.1 | 421 | 0.070 | 0.088 |
| 0.1-0.2 | 922 | 0.151 | 0.141 |
| 0.2-0.3 | 1000 | 0.246 | 0.197 |
| 0.3-0.4 | 550 | 0.346 | 0.242 |
| 0.4-0.5 | 260 | 0.440 | 0.262 |
| 0.5-0.6 | 99 | 0.540 | 0.303 |
| 0.6-0.7 | 37 | 0.642 | 0.541 |
| 0.7-0.8 * | 11 | 0.717 | 0.545 |

`*` = fewer than 30 flights in the bin: the observed rate moves by 1/n per flight, so these points wander a long way on their own.

## Most confident correct calls

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| BR 872 | 2026-12-27 | EVA | TPE | 0.72 | 31.5 | 24 min |
| VJ 985 | 2026-12-26 | VJC | PQC | 0.72 | 33.2 | 124 min |
| CI 920 | 2026-12-24 | CAL | TPE | 0.71 | 35.5 | 47 min |
| RA 410 | 2026-12-29 | RNA | KTM | 0.71 | 57.8 | 187 min |
| JX 236 | 2026-12-27 | SJX | TPE | 0.71 | 32.8 | 20 min |

That table is picked *after* the fact — it can only ever contain wins. The honest counterpart: of **all 11 calls published at P ≥ 70%**, 6 were actually more than 15 minutes late (55%).

## Biggest misses

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| KE 2002 | 2026-12-30 | KAL | ICN | 0.03 | 2.5 | 22 min |
| UO 854 | 2026-12-27 | HKE | NRT | 0.04 | -4.2 | 22 min |
| MU 726 | 2026-12-25 | CES | PVG | 0.04 | 0.4 | 304 min |
| JX 236 | 2026-12-24 | SJX | TPE | 0.76 | 42.3 | 6 min |
| JX 236 | 2026-12-26 | SJX | TPE | 0.73 | 35.8 | -1 min |

## By model version

| model_version | n | AUC | Brier | log loss | MAE (min) | first scored | last scored |
|---|---:|---:|---:|---:|---:|---|---|
| af094b7@2026-12-27T10:17:08+00:00 | 1480 | 0.6859 | 0.1484 | 0.4645 | 13.9 | 2026-12-27T13:45:00+00:00 | 2026-12-30T14:47:44+00:00 |
| be592e0@2026-12-13T17:42:08+00:00 | 1820 | 0.5960 | 0.1601 | 0.5011 | 16.0 | 2026-12-23T20:05:23+00:00 | 2026-12-27T06:09:41+00:00 |

Live confirmation that a newer model version is actually better takes weeks to accrue at this cron cadence — a version with few matured predictions here is not yet evidence either way.

Model versions in window: {'af094b7@2026-12-27T10:17:08+00:00': 1480, 'be592e0@2026-12-13T17:42:08+00:00': 1820}
