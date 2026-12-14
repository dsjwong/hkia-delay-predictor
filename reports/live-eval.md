# Live evaluation — predictions vs actuals

Generated 2026-12-14T07:49:21+00:00. Window: flights departed in the last 7 days; per flight, the last prediction written before its actual departure. Matured predictions: **2825**.

Dates 2026-12-07..2026-12-14; observed P(delay > 15) = 0.3073; median lead time between last score and departure = 437.0 min.

| predictor | AUC | Brier | log loss | MAE (min) |
|---|---|---|---|---|
| model | 0.675 | 0.1999 | 0.5873 | 19.276 |
| baseline_airline_hour | 0.619 | 0.2078 | 0.6229 | 18.508 |
| naive_rate | 0.5 | 0.2128 | 0.6169 | 17.711 |

Coverage: **2825 of 3100** departures in the window (91.1%) carry a prediction written before they left; the rest were never scored in time and are excluded. They are not a random sample — a flight the cron misses is usually one that departed shortly after being scheduled — so the observed late rate above is the rate among *scored* flights, a little higher than the airport's.

## Model minus airline × hour baseline

Paired bootstrap, 2,000 resamples over the 2825 matured flights.

| metric | delta | 95 % CI | separable from noise? |
|---|---:|---|---|
| auc | +0.0560 | [+0.0332, +0.0795] | **yes** |
| brier | -0.0079 | [-0.0150, -0.0009] | **yes** |
| logloss | -0.0356 | [-0.0624, -0.0140] | **yes** |
| mae | +0.77 | [+0.3879, +1.1343] | no — CI straddles 0 |

The model is separably better on: auc, brier, logloss. A metric whose CI straddles 0 is a margin this window cannot distinguish from luck — it is reported, not claimed.

## Per day

| date | n | delayed > 15 | model AUC | baseline AUC | model Brier | model MAE | baseline MAE |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-12-07 † | 159 | 0.2453 | 0.5844 | 0.5594 | 0.1810 | 17.0 | 20.0 |
| 2026-12-08 | 422 | 0.2441 | 0.5956 | 0.6199 | 0.1915 | 15.8 | 16.4 |
| 2026-12-09 | 430 | 0.5442 | 0.6770 | 0.6653 | 0.2434 | 26.2 | 25.3 |
| 2026-12-10 | 425 | 0.2471 | 0.6097 | 0.6174 | 0.1950 | 18.8 | 16.2 |
| 2026-12-11 | 446 | 0.3386 | 0.6392 | 0.5853 | 0.2244 | 22.5 | 20.3 |
| 2026-12-12 | 438 | 0.1781 | 0.7081 | 0.6601 | 0.1428 | 13.8 | 15.3 |
| 2026-12-13 | 449 | 0.3163 | 0.6427 | 0.6595 | 0.2080 | 19.7 | 17.4 |
| 2026-12-14 *† | 56 | 0.2857 | 0.5945 | 0.5875 | 0.2080 | 15.2 | 15.0 |

`*` = thin day (< 100 flights — AUC standard error is large, treat as noise). `†` = partial day (the rolling window starts and ends part-way through a day).

## By forecast horizon (minutes between the last score and the **scheduled** departure)

| horizon | n | delayed > 15 | model AUC | baseline AUC | model MAE |
|---|---:|---:|---:|---:|---:|
| after STD * | 56 | 0.8214 | 0.7000 | 0.5565 | 59.2 |
| < 30 min * | 85 | 0.3294 | 0.8120 | 0.6902 | 17.3 |
| 30–120 min | 288 | 0.2639 | 0.7174 | 0.6122 | 19.8 |
| 2–12 h | 2006 | 0.3185 | 0.6504 | 0.6088 | 19.0 |
| > 12 h | 390 | 0.2026 | 0.6307 | 0.6159 | 14.9 |

`*` = thin bucket (< 100 flights — AUC standard error is large, treat as noise). The horizon is measured against the *timetable*, not the actual departure: `actual_ts - scored_at` would be a function of the delay itself (a flight is only ever scored 6 h before it leaves because it left 6 h late), so bucketing on it would stratify by the outcome. `after STD` = the last score was written after the scheduled time, i.e. the flight was already visibly running late.

## Calibration on live data (10 equal-width probability bins)

| bin | n | pred_mean | obs_rate |
|---|---:|---:|---:|
| 0.0-0.1 | 113 | 0.077 | 0.115 |
| 0.1-0.2 | 467 | 0.152 | 0.173 |
| 0.2-0.3 | 584 | 0.251 | 0.226 |
| 0.3-0.4 | 567 | 0.349 | 0.284 |
| 0.4-0.5 | 454 | 0.447 | 0.313 |
| 0.5-0.6 | 285 | 0.542 | 0.404 |
| 0.6-0.7 | 123 | 0.642 | 0.610 |
| 0.7-0.8 | 128 | 0.755 | 0.539 |
| 0.8-0.9 | 104 | 0.835 | 0.769 |

## Most confident correct calls

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| HB 320 | 2026-12-09 | HGB | NRT | 0.89 | 47.9 | 68 min |
| CX 598 | 2026-12-09 | CPA | KIX | 0.87 | 48.7 | 60 min |
| CX 536 | 2026-12-09 | CPA | NGO | 0.87 | 45.5 | 127 min |
| CX 520 | 2026-12-09 | CPA | NRT | 0.87 | 48.5 | 157 min |
| CX 111 | 2026-12-09 | CPA | SYD | 0.87 | 49.6 | 21 min |

That table is picked *after* the fact — it can only ever contain wins. The honest counterpart: of **all 233 calls published at P ≥ 70%**, 149 were actually more than 15 minutes late (64%).

## Biggest misses

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| HU 706 | 2026-12-12 | CHH | HAK | 0.05 | 0.7 | 31 min |
| CA 118 | 2026-12-13 | CCA | PEK | 0.07 | 9.6 | 43 min |
| UO 134 | 2026-12-07 | HKE | KHH | 0.07 | 0.3 | 21 min |
| CX 135 | 2026-12-09 | CPA | MEL | 0.87 | 48.0 | 3 min |
| CX 797 | 2026-12-09 | CPA | CGK | 0.87 | 53.8 | 7 min |

## By model version

| model_version | n | AUC | Brier | log loss | MAE (min) | first scored | last scored |
|---|---:|---:|---:|---:|---:|---|---|
| e2c2178@2026-11-22T11:25:36+00:00 | 2825 | 0.6750 | 0.1999 | 0.5873 | 19.3 | 2026-12-06T16:41:10+00:00 | 2026-12-13T08:01:55+00:00 |

Live confirmation that a newer model version is actually better takes weeks to accrue at this cron cadence — a version with few matured predictions here is not yet evidence either way.

Model versions in window: {'e2c2178@2026-11-22T11:25:36+00:00': 2825}
