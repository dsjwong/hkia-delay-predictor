# Live evaluation — predictions vs actuals

Generated 2026-12-20T21:32:10+00:00. Window: flights departed in the last 7 days; per flight, the last prediction written before its actual departure. Matured predictions: **3155**.

Dates 2026-12-14..2026-12-21; observed P(delay > 15) = 0.2; median lead time between last score and departure = 199.8 min.

| predictor | AUC | Brier | log loss | MAE (min) |
|---|---|---|---|---|
| model | 0.6324 | 0.1618 | 0.5025 | 16.489 |
| baseline_airline_hour | 0.6168 | 0.1588 | 0.5104 | 15.203 |
| naive_rate | 0.5 | 0.16 | 0.5004 | 12.442 |

Coverage: **3155 of 3197** departures in the window (98.7%) carry a prediction written before they left; the rest were never scored in time and are excluded. They are not a random sample — a flight the cron misses is usually one that departed shortly after being scheduled — so the observed late rate above is the rate among *scored* flights, a little higher than the airport's.

## Model minus airline × hour baseline

Paired bootstrap, 2,000 resamples over the 3155 matured flights.

| metric | delta | 95 % CI | separable from noise? |
|---|---:|---|---|
| auc | +0.0156 | [-0.0083, +0.0378] | no — CI straddles 0 |
| brier | +0.0030 | [-0.0007, +0.0066] | no — CI straddles 0 |
| logloss | -0.0079 | [-0.0278, +0.0093] | no — CI straddles 0 |
| mae | +1.29 | [+0.9440, +1.6337] | no — CI straddles 0 |

None of the margins clear the noise on this much data yet. A metric whose CI straddles 0 is a margin this window cannot distinguish from luck — it is reported, not claimed.

## Per day

| date | n | delayed > 15 | model AUC | baseline AUC | model Brier | model MAE | baseline MAE |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-12-14 † | 404 | 0.1683 | 0.6232 | 0.5965 | 0.1585 | 16.2 | 14.8 |
| 2026-12-15 | 430 | 0.1488 | 0.6104 | 0.6072 | 0.1274 | 11.7 | 13.7 |
| 2026-12-16 | 438 | 0.1712 | 0.5814 | 0.6361 | 0.1457 | 13.0 | 14.6 |
| 2026-12-17 | 450 | 0.1578 | 0.6097 | 0.6159 | 0.1373 | 12.4 | 15.6 |
| 2026-12-18 | 467 | 0.2099 | 0.6329 | 0.5948 | 0.1704 | 18.0 | 14.8 |
| 2026-12-19 | 460 | 0.2630 | 0.7130 | 0.6738 | 0.1886 | 27.2 | 17.0 |
| 2026-12-20 | 463 | 0.2678 | 0.5816 | 0.6051 | 0.1980 | 16.9 | 16.0 |
| 2026-12-21 *† | 43 | 0.2326 | 0.5485 | 0.6712 | 0.1867 | 11.6 | 12.6 |

`*` = thin day (< 100 flights — AUC standard error is large, treat as noise). `†` = partial day (the rolling window starts and ends part-way through a day).

## By forecast horizon (minutes between the last score and the **scheduled** departure)

| horizon | n | delayed > 15 | model AUC | baseline AUC | model MAE |
|---|---:|---:|---:|---:|---:|
| after STD * | 78 | 0.6795 | 0.6287 | 0.6842 | 60.5 |
| < 30 min | 230 | 0.1913 | 0.5229 | 0.5919 | 17.4 |
| 30–120 min | 754 | 0.2228 | 0.6487 | 0.6032 | 15.1 |
| 2–12 h | 1643 | 0.1887 | 0.6441 | 0.6212 | 16.4 |
| > 12 h | 450 | 0.1244 | 0.5924 | 0.6505 | 11.0 |

`*` = thin bucket (< 100 flights — AUC standard error is large, treat as noise). The horizon is measured against the *timetable*, not the actual departure: `actual_ts - scored_at` would be a function of the delay itself (a flight is only ever scored 6 h before it leaves because it left 6 h late), so bucketing on it would stratify by the outcome. `after STD` = the last score was written after the scheduled time, i.e. the flight was already visibly running late.

## Calibration on live data (10 equal-width probability bins)

| bin | n | pred_mean | obs_rate |
|---|---:|---:|---:|
| 0.0-0.1 | 344 | 0.070 | 0.116 |
| 0.1-0.2 | 794 | 0.152 | 0.142 |
| 0.2-0.3 | 741 | 0.248 | 0.175 |
| 0.3-0.4 | 615 | 0.346 | 0.202 |
| 0.4-0.5 | 430 | 0.444 | 0.260 |
| 0.5-0.6 | 170 | 0.543 | 0.412 |
| 0.6-0.7 | 47 | 0.642 | 0.638 |
| 0.7-0.8 * | 13 | 0.743 | 0.846 |
| 0.8-0.9 * | 1 | 0.858 | 1.000 |

`*` = fewer than 30 flights in the bin: the observed rate moves by 1/n per flight, so these points wander a long way on their own.

## Most confident correct calls

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| RA 410 | 2026-12-15 | RNA | KTM | 0.86 | 68.8 | 111 min |
| BR 872 | 2026-12-19 | EVA | TPE | 0.78 | 49.1 | 119 min |
| BR 870 | 2026-12-19 | EVA | TPE | 0.77 | 50.2 | 52 min |
| BR 858 | 2026-12-19 | EVA | TPE | 0.76 | 47.6 | 63 min |
| CI 920 | 2026-12-19 | CAL | TPE | 0.74 | 46.7 | 47 min |

That table is picked *after* the fact — it can only ever contain wins. The honest counterpart: of **all 14 calls published at P ≥ 70%**, 12 were actually more than 15 minutes late (86%).

## Biggest misses

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| UO 854 | 2026-12-16 | HKE | NRT | 0.04 | -5.6 | 66 min |
| QR 815 | 2026-12-21 | QTR | DOH | 0.04 | 4.3 | 61 min |
| UO 704 | 2026-12-20 | HKE | BKK | 0.05 | 1.4 | 39 min |
| LX 139 | 2026-12-18 | SWR | ZRH | 0.79 | 43.1 | 11 min |
| LX 139 | 2026-12-16 | SWR | ZRH | 0.73 | 27.1 | 9 min |

## By model version

| model_version | n | AUC | Brier | log loss | MAE (min) | first scored | last scored |
|---|---:|---:|---:|---:|---:|---|---|
| be592e0@2026-12-13T17:42:08+00:00 | 3137 | 0.6309 | 0.1626 | 0.5044 | 16.5 | 2026-12-13T23:56:56+00:00 | 2026-12-20T15:56:47+00:00 |
| e2c2178@2026-11-22T11:25:36+00:00 * | 18 | — | 0.0277 | 0.1730 | 6.5 | 2026-12-13T08:01:55+00:00 | 2026-12-13T08:01:55+00:00 |

`*` = thin (< 100 flights — AUC standard error is large, treat as noise). Live confirmation that a newer model version is actually better takes weeks to accrue at this cron cadence — a version with few matured predictions here is not yet evidence either way.

Model versions in window: {'be592e0@2026-12-13T17:42:08+00:00': 3137, 'e2c2178@2026-11-22T11:25:36+00:00': 18}
