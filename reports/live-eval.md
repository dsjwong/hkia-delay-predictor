# Live evaluation — predictions vs actuals

Generated 2027-01-01T23:33:28+00:00. Window: flights departed in the last 7 days; per flight, the last prediction written before its actual departure. Matured predictions: **3282**.

Dates 2026-12-26..2027-01-02; observed P(delay > 15) = 0.191; median lead time between last score and departure = 204.7 min.

| predictor | AUC | Brier | log loss | MAE (min) |
|---|---|---|---|---|
| model | 0.6412 | 0.1512 | 0.4746 | 14.892 |
| baseline_airline_hour | 0.6072 | 0.1553 | 0.5056 | 16.432 |
| naive_rate | 0.5 | 0.1545 | 0.4877 | 13.32 |

Coverage: **3282 of 3329** departures in the window (98.6%) carry a prediction written before they left; the rest were never scored in time and are excluded. They are not a random sample — a flight the cron misses is usually one that departed shortly after being scheduled — so the observed late rate above is the rate among *scored* flights, a little higher than the airport's.

## Model minus airline × hour baseline

Paired bootstrap, 2,000 resamples over the 3282 matured flights.

| metric | delta | 95 % CI | separable from noise? |
|---|---:|---|---|
| auc | +0.0340 | [+0.0105, +0.0563] | **yes** |
| brier | -0.0041 | [-0.0074, -0.0009] | **yes** |
| logloss | -0.0310 | [-0.0514, -0.0138] | **yes** |
| mae | -1.54 | [-1.7907, -1.2942] | **yes** |

The model is separably better on: auc, brier, logloss, mae. A metric whose CI straddles 0 is a margin this window cannot distinguish from luck — it is reported, not claimed.

## Per day

| date | n | delayed > 15 | model AUC | baseline AUC | model Brier | model MAE | baseline MAE |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-12-26 † | 425 | 0.2047 | 0.6360 | 0.6095 | 0.1576 | 15.4 | 17.2 |
| 2026-12-27 | 470 | 0.1766 | 0.5635 | 0.5317 | 0.1778 | 20.4 | 17.4 |
| 2026-12-28 | 481 | 0.2640 | 0.6429 | 0.5949 | 0.1844 | 18.6 | 19.1 |
| 2026-12-29 | 467 | 0.1478 | 0.7083 | 0.6679 | 0.1189 | 10.8 | 14.1 |
| 2026-12-30 | 470 | 0.1745 | 0.6806 | 0.6543 | 0.1336 | 11.7 | 15.1 |
| 2026-12-31 | 463 | 0.1793 | 0.6159 | 0.6059 | 0.1445 | 11.6 | 13.8 |
| 2027-01-01 | 473 | 0.1924 | 0.6826 | 0.6057 | 0.1428 | 16.0 | 18.7 |
| 2027-01-02 *† | 33 | 0.1515 | 0.5857 | 0.5679 | 0.1237 | 9.6 | 10.4 |

`*` = thin day (< 100 flights — AUC standard error is large, treat as noise). `†` = partial day (the rolling window starts and ends part-way through a day).

## By forecast horizon (minutes between the last score and the **scheduled** departure)

| horizon | n | delayed > 15 | model AUC | baseline AUC | model MAE |
|---|---:|---:|---:|---:|---:|
| after STD * | 89 | 0.7416 | 0.7852 | 0.7049 | 50.7 |
| < 30 min | 221 | 0.2217 | 0.6895 | 0.6255 | 17.2 |
| 30–120 min | 726 | 0.1722 | 0.6435 | 0.5971 | 14.8 |
| 2–12 h | 2116 | 0.1739 | 0.6389 | 0.6026 | 13.5 |
| > 12 h | 130 | 0.1462 | 0.5899 | 0.5258 | 9.8 |

`*` = thin bucket (< 100 flights — AUC standard error is large, treat as noise). The horizon is measured against the *timetable*, not the actual departure: `actual_ts - scored_at` would be a function of the delay itself (a flight is only ever scored 6 h before it leaves because it left 6 h late), so bucketing on it would stratify by the outcome. `after STD` = the last score was written after the scheduled time, i.e. the flight was already visibly running late.

## Calibration on live data (10 equal-width probability bins)

| bin | n | pred_mean | obs_rate |
|---|---:|---:|---:|
| 0.0-0.1 | 463 | 0.071 | 0.082 |
| 0.1-0.2 | 1048 | 0.151 | 0.142 |
| 0.2-0.3 | 1052 | 0.244 | 0.208 |
| 0.3-0.4 | 426 | 0.340 | 0.275 |
| 0.4-0.5 | 187 | 0.443 | 0.342 |
| 0.5-0.6 | 71 | 0.540 | 0.296 |
| 0.6-0.7 * | 28 | 0.635 | 0.536 |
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
| UO 260 | 2026-12-26 | HKE | PKX | 0.04 | -1.3 | 23 min |
| JX 236 | 2026-12-26 | SJX | TPE | 0.73 | 35.8 | -1 min |
| JX 234 | 2026-12-27 | SJX | TPE | 0.71 | 35.6 | 9 min |

## By model version

| model_version | n | AUC | Brier | log loss | MAE (min) | first scored | last scored |
|---|---:|---:|---:|---:|---:|---|---|
| af094b7@2026-12-27T10:17:08+00:00 | 2408 | 0.6778 | 0.1453 | 0.4582 | 13.8 | 2026-12-27T13:45:00+00:00 | 2027-01-01T10:35:48+00:00 |
| be592e0@2026-12-13T17:42:08+00:00 | 874 | 0.5816 | 0.1673 | 0.5200 | 17.8 | 2026-12-25T14:23:43+00:00 | 2026-12-27T06:09:41+00:00 |

Live confirmation that a newer model version is actually better takes weeks to accrue at this cron cadence — a version with few matured predictions here is not yet evidence either way.

Model versions in window: {'af094b7@2026-12-27T10:17:08+00:00': 2408, 'be592e0@2026-12-13T17:42:08+00:00': 874}
