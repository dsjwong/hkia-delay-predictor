# Live evaluation — predictions vs actuals

Generated 2026-12-15T13:53:20+00:00. Window: flights departed in the last 7 days; per flight, the last prediction written before its actual departure. Matured predictions: **2967**.

Dates 2026-12-08..2026-12-15; observed P(delay > 15) = 0.2851; median lead time between last score and departure = 446.3 min.

| predictor | AUC | Brier | log loss | MAE (min) |
|---|---|---|---|---|
| model | 0.6896 | 0.1904 | 0.566 | 18.811 |
| baseline_airline_hour | 0.6106 | 0.1984 | 0.5967 | 17.799 |
| naive_rate | 0.5 | 0.2038 | 0.5977 | 16.616 |

Coverage: **2967 of 3360** departures in the window (88.3%) carry a prediction written before they left; the rest were never scored in time and are excluded. They are not a random sample — a flight the cron misses is usually one that departed shortly after being scheduled — so the observed late rate above is the rate among *scored* flights, a little higher than the airport's.

## Model minus airline × hour baseline

Paired bootstrap, 2,000 resamples over the 2967 matured flights.

| metric | delta | 95 % CI | separable from noise? |
|---|---:|---|---|
| auc | +0.0790 | [+0.0563, +0.1002] | **yes** |
| brier | -0.0080 | [-0.0147, -0.0012] | **yes** |
| logloss | -0.0307 | [-0.0526, -0.0093] | **yes** |
| mae | +1.01 | [+0.6585, +1.3710] | no — CI straddles 0 |

The model is separably better on: auc, brier, logloss. A metric whose CI straddles 0 is a margin this window cannot distinguish from luck — it is reported, not claimed.

## Per day

| date | n | delayed > 15 | model AUC | baseline AUC | model Brier | model MAE | baseline MAE |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-12-08 *† | 29 | 0.3448 | 0.8632 | 0.7000 | 0.1887 | 17.7 | 18.4 |
| 2026-12-09 | 430 | 0.5442 | 0.6770 | 0.6653 | 0.2434 | 26.2 | 25.3 |
| 2026-12-10 | 425 | 0.2471 | 0.6097 | 0.6174 | 0.1950 | 18.8 | 16.2 |
| 2026-12-11 | 446 | 0.3386 | 0.6392 | 0.5853 | 0.2244 | 22.5 | 20.3 |
| 2026-12-12 | 438 | 0.1781 | 0.7081 | 0.6601 | 0.1428 | 13.8 | 15.3 |
| 2026-12-13 | 449 | 0.3163 | 0.6427 | 0.6595 | 0.2080 | 19.7 | 17.4 |
| 2026-12-14 | 446 | 0.1861 | 0.5778 | 0.5514 | 0.1678 | 16.4 | 15.1 |
| 2026-12-15 † | 304 | 0.1414 | 0.4697 | 0.5024 | 0.1346 | 12.4 | 13.7 |

`*` = thin day (< 100 flights — AUC standard error is large, treat as noise). `†` = partial day (the rolling window starts and ends part-way through a day).

## By forecast horizon (minutes between the last score and the **scheduled** departure)

| horizon | n | delayed > 15 | model AUC | baseline AUC | model MAE |
|---|---:|---:|---:|---:|---:|
| after STD * | 58 | 0.7759 | 0.7897 | 0.6521 | 51.3 |
| < 30 min * | 96 | 0.2917 | 0.8561 | 0.6930 | 17.4 |
| 30–120 min | 321 | 0.2555 | 0.7456 | 0.6271 | 17.7 |
| 2–12 h | 1875 | 0.3115 | 0.6530 | 0.6088 | 19.8 |
| > 12 h | 617 | 0.1734 | 0.6165 | 0.5729 | 13.4 |

`*` = thin bucket (< 100 flights — AUC standard error is large, treat as noise). The horizon is measured against the *timetable*, not the actual departure: `actual_ts - scored_at` would be a function of the delay itself (a flight is only ever scored 6 h before it leaves because it left 6 h late), so bucketing on it would stratify by the outcome. `after STD` = the last score was written after the scheduled time, i.e. the flight was already visibly running late.

## Calibration on live data (10 equal-width probability bins)

| bin | n | pred_mean | obs_rate |
|---|---:|---:|---:|
| 0.0-0.1 | 152 | 0.075 | 0.112 |
| 0.1-0.2 | 520 | 0.153 | 0.152 |
| 0.2-0.3 | 604 | 0.249 | 0.199 |
| 0.3-0.4 | 594 | 0.348 | 0.256 |
| 0.4-0.5 | 465 | 0.444 | 0.303 |
| 0.5-0.6 | 276 | 0.542 | 0.409 |
| 0.6-0.7 | 127 | 0.642 | 0.606 |
| 0.7-0.8 | 126 | 0.755 | 0.540 |
| 0.8-0.9 | 103 | 0.835 | 0.767 |

## Most confident correct calls

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| HB 320 | 2026-12-09 | HGB | NRT | 0.89 | 47.9 | 68 min |
| CX 598 | 2026-12-09 | CPA | KIX | 0.87 | 48.7 | 60 min |
| CX 536 | 2026-12-09 | CPA | NGO | 0.87 | 45.5 | 127 min |
| CX 520 | 2026-12-09 | CPA | NRT | 0.87 | 48.5 | 157 min |
| CX 111 | 2026-12-09 | CPA | SYD | 0.87 | 49.6 | 21 min |

That table is picked *after* the fact — it can only ever contain wins. The honest counterpart: of **all 230 calls published at P ≥ 70%**, 147 were actually more than 15 minutes late (64%).

## Biggest misses

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| TW 640 | 2026-12-15 | TWB | PUS | 0.05 | 0.7 | 29 min |
| CA 118 | 2026-12-15 | CCA | PEK | 0.05 | 5.4 | 27 min |
| HU 706 | 2026-12-12 | CHH | HAK | 0.05 | 0.7 | 31 min |
| CX 135 | 2026-12-09 | CPA | MEL | 0.87 | 48.0 | 3 min |
| CX 797 | 2026-12-09 | CPA | CGK | 0.87 | 53.8 | 7 min |

## By model version

| model_version | n | AUC | Brier | log loss | MAE (min) | first scored | last scored |
|---|---:|---:|---:|---:|---:|---|---|
| be592e0@2026-12-13T17:42:08+00:00 | 690 | 0.5686 | 0.1514 | 0.4814 | 14.8 | 2026-12-13T23:56:56+00:00 | 2026-12-14T11:42:55+00:00 |
| e2c2178@2026-11-22T11:25:36+00:00 | 2277 | 0.6902 | 0.2022 | 0.5917 | 20.0 | 2026-12-08T04:42:47+00:00 | 2026-12-13T08:01:55+00:00 |

Live confirmation that a newer model version is actually better takes weeks to accrue at this cron cadence — a version with few matured predictions here is not yet evidence either way.

Model versions in window: {'be592e0@2026-12-13T17:42:08+00:00': 690, 'e2c2178@2026-11-22T11:25:36+00:00': 2277}
