# Live evaluation — predictions vs actuals

Generated 2026-12-16T08:30:38+00:00. Window: flights departed in the last 7 days; per flight, the last prediction written before its actual departure. Matured predictions: **2967**.

Dates 2026-12-09..2026-12-16; observed P(delay > 15) = 0.2444; median lead time between last score and departure = 473.2 min.

| predictor | AUC | Brier | log loss | MAE (min) |
|---|---|---|---|---|
| model | 0.6708 | 0.182 | 0.5459 | 17.449 |
| baseline_airline_hour | 0.6155 | 0.1793 | 0.5571 | 16.428 |
| naive_rate | 0.5 | 0.1846 | 0.556 | 14.646 |

Coverage: **2967 of 3251** departures in the window (91.3%) carry a prediction written before they left; the rest were never scored in time and are excluded. They are not a random sample — a flight the cron misses is usually one that departed shortly after being scheduled — so the observed late rate above is the rate among *scored* flights, a little higher than the airport's.

## Model minus airline × hour baseline

Paired bootstrap, 2,000 resamples over the 2967 matured flights.

| metric | delta | 95 % CI | separable from noise? |
|---|---:|---|---|
| auc | +0.0553 | [+0.0319, +0.0789] | **yes** |
| brier | +0.0027 | [-0.0028, +0.0081] | no — CI straddles 0 |
| logloss | -0.0112 | [-0.0343, +0.0101] | no — CI straddles 0 |
| mae | +1.02 | [+0.7178, +1.3315] | no — CI straddles 0 |

The model is separably better on: auc. A metric whose CI straddles 0 is a margin this window cannot distinguish from luck — it is reported, not claimed.

## Per day

| date | n | delayed > 15 | model AUC | baseline AUC | model Brier | model MAE | baseline MAE |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-12-09 † | 146 | 0.4452 | 0.5930 | 0.6098 | 0.2932 | 31.6 | 23.8 |
| 2026-12-10 | 425 | 0.2471 | 0.6097 | 0.6174 | 0.1950 | 18.8 | 16.2 |
| 2026-12-11 | 446 | 0.3386 | 0.6392 | 0.5853 | 0.2244 | 22.5 | 20.3 |
| 2026-12-12 | 438 | 0.1781 | 0.7081 | 0.6601 | 0.1428 | 13.8 | 15.3 |
| 2026-12-13 | 449 | 0.3163 | 0.6427 | 0.6595 | 0.2080 | 19.7 | 17.4 |
| 2026-12-14 | 446 | 0.1861 | 0.5778 | 0.5514 | 0.1678 | 16.4 | 15.1 |
| 2026-12-15 | 430 | 0.1488 | 0.6104 | 0.6072 | 0.1274 | 11.7 | 13.7 |
| 2026-12-16 † | 187 | 0.1979 | 0.6440 | 0.6382 | 0.1532 | 10.0 | 11.6 |

`†` = partial day (the rolling window starts and ends part-way through a day).

## By forecast horizon (minutes between the last score and the **scheduled** departure)

| horizon | n | delayed > 15 | model AUC | baseline AUC | model MAE |
|---|---:|---:|---:|---:|---:|
| after STD * | 37 | 0.6757 | 0.7500 | 0.6717 | 55.4 |
| < 30 min * | 83 | 0.2289 | 0.7780 | 0.5896 | 17.1 |
| 30–120 min | 289 | 0.2007 | 0.7073 | 0.6367 | 15.1 |
| 2–12 h | 1790 | 0.2760 | 0.6420 | 0.6141 | 19.1 |
| > 12 h | 768 | 0.1680 | 0.6375 | 0.6102 | 12.6 |

`*` = thin bucket (< 100 flights — AUC standard error is large, treat as noise). The horizon is measured against the *timetable*, not the actual departure: `actual_ts - scored_at` would be a function of the delay itself (a flight is only ever scored 6 h before it leaves because it left 6 h late), so bucketing on it would stratify by the outcome. `after STD` = the last score was written after the scheduled time, i.e. the flight was already visibly running late.

## Calibration on live data (10 equal-width probability bins)

| bin | n | pred_mean | obs_rate |
|---|---:|---:|---:|
| 0.0-0.1 | 204 | 0.072 | 0.093 |
| 0.1-0.2 | 582 | 0.154 | 0.131 |
| 0.2-0.3 | 654 | 0.249 | 0.193 |
| 0.3-0.4 | 606 | 0.347 | 0.252 |
| 0.4-0.5 | 455 | 0.444 | 0.297 |
| 0.5-0.6 | 264 | 0.542 | 0.417 |
| 0.6-0.7 | 95 | 0.639 | 0.589 |
| 0.7-0.8 | 60 | 0.754 | 0.350 |
| 0.8-0.9 | 47 | 0.833 | 0.617 |

## Most confident correct calls

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| CX 111 | 2026-12-09 | CPA | SYD | 0.87 | 49.6 | 21 min |
| CX 502 | 2026-12-09 | CPA | KIX | 0.86 | 52.0 | 50 min |
| CX 701 | 2026-12-09 | CPA | BKK | 0.86 | 47.6 | 41 min |
| RA 410 | 2026-12-15 | RNA | KTM | 0.86 | 68.8 | 111 min |
| CX 362 | 2026-12-09 | CPA | PVG | 0.86 | 49.8 | 21 min |

That table is picked *after* the fact — it can only ever contain wins. The honest counterpart: of **all 108 calls published at P ≥ 70%**, 50 were actually more than 15 minutes late (46%).

## Biggest misses

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| UO 854 | 2026-12-16 | HKE | NRT | 0.04 | -5.6 | 66 min |
| TW 640 | 2026-12-15 | TWB | PUS | 0.05 | 0.7 | 29 min |
| CA 118 | 2026-12-15 | CCA | PEK | 0.05 | 5.4 | 27 min |
| CX 135 | 2026-12-09 | CPA | MEL | 0.87 | 48.0 | 3 min |
| CX 797 | 2026-12-09 | CPA | CGK | 0.87 | 53.8 | 7 min |

## By model version

| model_version | n | AUC | Brier | log loss | MAE (min) | first scored | last scored |
|---|---:|---:|---:|---:|---:|---|---|
| be592e0@2026-12-13T17:42:08+00:00 | 1003 | 0.6032 | 0.1465 | 0.4663 | 13.3 | 2026-12-13T23:56:56+00:00 | 2026-12-15T09:03:01+00:00 |
| e2c2178@2026-11-22T11:25:36+00:00 | 1964 | 0.6680 | 0.2001 | 0.5865 | 19.6 | 2026-12-09T01:58:41+00:00 | 2026-12-13T08:01:55+00:00 |

Live confirmation that a newer model version is actually better takes weeks to accrue at this cron cadence — a version with few matured predictions here is not yet evidence either way.

Model versions in window: {'be592e0@2026-12-13T17:42:08+00:00': 1003, 'e2c2178@2026-11-22T11:25:36+00:00': 1964}
