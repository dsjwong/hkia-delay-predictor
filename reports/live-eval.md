# Live evaluation — predictions vs actuals

Generated 2026-12-31T23:32:39+00:00. Window: flights departed in the last 7 days; per flight, the last prediction written before its actual departure. Matured predictions: **3293**.

Dates 2026-12-25..2027-01-01; observed P(delay > 15) = 0.1886; median lead time between last score and departure = 204.3 min.

| predictor | AUC | Brier | log loss | MAE (min) |
|---|---|---|---|---|
| model | 0.6226 | 0.153 | 0.4802 | 14.624 |
| baseline_airline_hour | 0.5946 | 0.156 | 0.5114 | 16.024 |
| naive_rate | 0.5 | 0.153 | 0.4842 | 12.76 |

Coverage: **3293 of 3341** departures in the window (98.6%) carry a prediction written before they left; the rest were never scored in time and are excluded. They are not a random sample — a flight the cron misses is usually one that departed shortly after being scheduled — so the observed late rate above is the rate among *scored* flights, a little higher than the airport's.

## Model minus airline × hour baseline

Paired bootstrap, 2,000 resamples over the 3293 matured flights.

| metric | delta | 95 % CI | separable from noise? |
|---|---:|---|---|
| auc | +0.0280 | [+0.0062, +0.0514] | **yes** |
| brier | -0.0030 | [-0.0063, +0.0001] | no — CI straddles 0 |
| logloss | -0.0312 | [-0.0538, -0.0113] | **yes** |
| mae | -1.40 | [-1.6577, -1.1527] | **yes** |

The model is separably better on: auc, logloss, mae. A metric whose CI straddles 0 is a margin this window cannot distinguish from luck — it is reported, not claimed.

## Per day

| date | n | delayed > 15 | model AUC | baseline AUC | model Brier | model MAE | baseline MAE |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-12-25 † | 429 | 0.1515 | 0.6126 | 0.5574 | 0.1414 | 13.5 | 15.4 |
| 2026-12-26 | 472 | 0.2225 | 0.5994 | 0.5754 | 0.1694 | 15.3 | 16.9 |
| 2026-12-27 | 470 | 0.1766 | 0.5635 | 0.5317 | 0.1778 | 20.4 | 17.4 |
| 2026-12-28 | 481 | 0.2640 | 0.6429 | 0.5949 | 0.1844 | 18.6 | 19.1 |
| 2026-12-29 | 467 | 0.1478 | 0.7083 | 0.6679 | 0.1189 | 10.8 | 14.1 |
| 2026-12-30 | 470 | 0.1745 | 0.6806 | 0.6543 | 0.1336 | 11.7 | 15.1 |
| 2026-12-31 | 463 | 0.1793 | 0.6159 | 0.6059 | 0.1445 | 11.6 | 13.8 |
| 2027-01-01 *† | 41 | 0.1707 | 0.6429 | 0.5189 | 0.1371 | 16.9 | 18.6 |

`*` = thin day (< 100 flights — AUC standard error is large, treat as noise). `†` = partial day (the rolling window starts and ends part-way through a day).

## By forecast horizon (minutes between the last score and the **scheduled** departure)

| horizon | n | delayed > 15 | model AUC | baseline AUC | model MAE |
|---|---:|---:|---:|---:|---:|
| after STD * | 89 | 0.7191 | 0.7581 | 0.6934 | 41.0 |
| < 30 min | 240 | 0.2208 | 0.7040 | 0.6335 | 17.7 |
| 30–120 min | 731 | 0.1614 | 0.6056 | 0.5731 | 14.2 |
| 2–12 h | 2140 | 0.1743 | 0.6167 | 0.5873 | 13.5 |
| > 12 h * | 93 | 0.1398 | 0.6620 | 0.6168 | 10.3 |

`*` = thin bucket (< 100 flights — AUC standard error is large, treat as noise). The horizon is measured against the *timetable*, not the actual departure: `actual_ts - scored_at` would be a function of the delay itself (a flight is only ever scored 6 h before it leaves because it left 6 h late), so bucketing on it would stratify by the outcome. `after STD` = the last score was written after the scheduled time, i.e. the flight was already visibly running late.

## Calibration on live data (10 equal-width probability bins)

| bin | n | pred_mean | obs_rate |
|---|---:|---:|---:|
| 0.0-0.1 | 441 | 0.070 | 0.088 |
| 0.1-0.2 | 1000 | 0.150 | 0.143 |
| 0.2-0.3 | 1034 | 0.245 | 0.202 |
| 0.3-0.4 | 487 | 0.343 | 0.259 |
| 0.4-0.5 | 217 | 0.441 | 0.272 |
| 0.5-0.6 | 77 | 0.539 | 0.299 |
| 0.6-0.7 | 30 | 0.637 | 0.600 |
| 0.7-0.8 * | 7 | 0.715 | 0.571 |

`*` = fewer than 30 flights in the bin: the observed rate moves by 1/n per flight, so these points wander a long way on their own.

## Most confident correct calls

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| BR 872 | 2026-12-27 | EVA | TPE | 0.72 | 31.5 | 24 min |
| VJ 985 | 2026-12-26 | VJC | PQC | 0.72 | 33.2 | 124 min |
| RA 410 | 2026-12-29 | RNA | KTM | 0.71 | 57.8 | 187 min |
| JX 236 | 2026-12-27 | SJX | TPE | 0.71 | 32.8 | 20 min |
| VJ 877 | 2026-12-26 | VJC | SGN | 0.69 | 34.6 | 39 min |

That table is picked *after* the fact — it can only ever contain wins. The honest counterpart: of **all 7 calls published at P ≥ 70%**, 4 were actually more than 15 minutes late (57%).

## Biggest misses

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| KE 2002 | 2026-12-30 | KAL | ICN | 0.03 | 2.5 | 22 min |
| UO 854 | 2026-12-27 | HKE | NRT | 0.04 | -4.2 | 22 min |
| MU 726 | 2026-12-25 | CES | PVG | 0.04 | 0.4 | 304 min |
| JX 236 | 2026-12-26 | SJX | TPE | 0.73 | 35.8 | -1 min |
| JX 234 | 2026-12-27 | SJX | TPE | 0.71 | 35.6 | 9 min |

## By model version

| model_version | n | AUC | Brier | log loss | MAE (min) | first scored | last scored |
|---|---:|---:|---:|---:|---:|---|---|
| af094b7@2026-12-27T10:17:08+00:00 | 1943 | 0.6770 | 0.1461 | 0.4598 | 13.4 | 2026-12-27T13:45:00+00:00 | 2026-12-31T16:35:34+00:00 |
| be592e0@2026-12-13T17:42:08+00:00 | 1350 | 0.5752 | 0.1629 | 0.5096 | 16.3 | 2026-12-24T20:09:22+00:00 | 2026-12-27T06:09:41+00:00 |

Live confirmation that a newer model version is actually better takes weeks to accrue at this cron cadence — a version with few matured predictions here is not yet evidence either way.

Model versions in window: {'af094b7@2026-12-27T10:17:08+00:00': 1943, 'be592e0@2026-12-13T17:42:08+00:00': 1350}
