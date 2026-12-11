# Live evaluation — predictions vs actuals

Generated 2026-12-11T09:12:33+00:00. Window: flights departed in the last 7 days; per flight, the last prediction written before its actual departure. Matured predictions: **2768**.

Dates 2026-12-04..2026-12-11; observed P(delay > 15) = 0.2533; median lead time between last score and departure = 302.5 min.

| predictor | AUC | Brier | log loss | MAE (min) |
|---|---|---|---|---|
| model | 0.7065 | 0.1708 | 0.5207 | 16.123 |
| baseline_airline_hour | 0.618 | 0.1833 | 0.5516 | 17.544 |
| naive_rate | 0.5 | 0.1891 | 0.5659 | 15.305 |

Coverage: **2768 of 3082** departures in the window (89.8%) carry a prediction written before they left; the rest were never scored in time and are excluded. They are not a random sample — a flight the cron misses is usually one that departed shortly after being scheduled — so the observed late rate above is the rate among *scored* flights, a little higher than the airport's.

## Model minus airline × hour baseline

Paired bootstrap, 2,000 resamples over the 2768 matured flights.

| metric | delta | 95 % CI | separable from noise? |
|---|---:|---|---|
| auc | +0.0885 | [+0.0643, +0.1125] | **yes** |
| brier | -0.0125 | [-0.0187, -0.0065] | **yes** |
| logloss | -0.0309 | [-0.0452, -0.0164] | **yes** |
| mae | -1.42 | [-1.7777, -1.0500] | **yes** |

The model is separably better on: auc, brier, logloss, mae. A metric whose CI straddles 0 is a margin this window cannot distinguish from luck — it is reported, not claimed.

## Per day

| date | n | delayed > 15 | model AUC | baseline AUC | model Brier | model MAE | baseline MAE |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-12-04 † | 137 | 0.2920 | 0.6879 | 0.6457 | 0.1916 | 17.0 | 19.5 |
| 2026-12-05 | 435 | 0.1241 | 0.6881 | 0.6751 | 0.1157 | 10.6 | 13.8 |
| 2026-12-06 | 447 | 0.1588 | 0.6681 | 0.6272 | 0.1260 | 11.6 | 15.2 |
| 2026-12-07 | 434 | 0.1935 | 0.6271 | 0.5844 | 0.1494 | 13.8 | 17.6 |
| 2026-12-08 | 422 | 0.2441 | 0.5956 | 0.6067 | 0.1915 | 15.8 | 16.8 |
| 2026-12-09 | 430 | 0.5442 | 0.6770 | 0.6624 | 0.2434 | 26.2 | 25.2 |
| 2026-12-10 | 425 | 0.2471 | 0.6097 | 0.6187 | 0.1950 | 18.8 | 16.4 |
| 2026-12-11 *† | 38 | 0.2632 | 0.7607 | 0.7357 | 0.1734 | 15.5 | 15.7 |

`*` = thin day (< 100 flights — AUC standard error is large, treat as noise). `†` = partial day (the rolling window starts and ends part-way through a day).

## By forecast horizon (minutes between the last score and the **scheduled** departure)

| horizon | n | delayed > 15 | model AUC | baseline AUC | model MAE |
|---|---:|---:|---:|---:|---:|
| after STD * | 66 | 0.8030 | 0.6865 | 0.4325 | 50.3 |
| < 30 min | 142 | 0.2324 | 0.7442 | 0.6008 | 11.1 |
| 30–120 min | 467 | 0.2184 | 0.7001 | 0.6045 | 14.7 |
| 2–12 h | 1933 | 0.2509 | 0.7014 | 0.6163 | 15.7 |
| > 12 h | 160 | 0.1750 | 0.7094 | 0.6982 | 16.0 |

`*` = thin bucket (< 100 flights — AUC standard error is large, treat as noise). The horizon is measured against the *timetable*, not the actual departure: `actual_ts - scored_at` would be a function of the delay itself (a flight is only ever scored 6 h before it leaves because it left 6 h late), so bucketing on it would stratify by the outcome. `after STD` = the last score was written after the scheduled time, i.e. the flight was already visibly running late.

## Calibration on live data (10 equal-width probability bins)

| bin | n | pred_mean | obs_rate |
|---|---:|---:|---:|
| 0.0-0.1 | 289 | 0.071 | 0.104 |
| 0.1-0.2 | 709 | 0.149 | 0.141 |
| 0.2-0.3 | 639 | 0.249 | 0.194 |
| 0.3-0.4 | 484 | 0.346 | 0.306 |
| 0.4-0.5 | 273 | 0.445 | 0.300 |
| 0.5-0.6 | 96 | 0.539 | 0.385 |
| 0.6-0.7 | 66 | 0.650 | 0.667 |
| 0.7-0.8 | 112 | 0.755 | 0.536 |
| 0.8-0.9 | 100 | 0.835 | 0.760 |

## Most confident correct calls

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| HB 320 | 2026-12-09 | HGB | NRT | 0.89 | 47.9 | 68 min |
| CX 598 | 2026-12-09 | CPA | KIX | 0.87 | 48.7 | 60 min |
| CX 536 | 2026-12-09 | CPA | NGO | 0.87 | 45.5 | 127 min |
| CX 520 | 2026-12-09 | CPA | NRT | 0.87 | 48.5 | 157 min |
| CX 111 | 2026-12-09 | CPA | SYD | 0.87 | 49.6 | 21 min |

That table is picked *after* the fact — it can only ever contain wins. The honest counterpart: of **all 213 calls published at P ≥ 70%**, 136 were actually more than 15 minutes late (64%).

## Biggest misses

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| UO 618 | 2026-12-07 | HKE | ICN | 0.02 | -5.7 | 21 min |
| UO 704 | 2026-12-07 | HKE | BKK | 0.03 | -0.2 | 20 min |
| HU 706 | 2026-12-05 | CHH | HAK | 0.04 | -4.7 | 19 min |
| CX 135 | 2026-12-09 | CPA | MEL | 0.87 | 48.0 | 3 min |
| CX 797 | 2026-12-09 | CPA | CGK | 0.87 | 53.8 | 7 min |

## By model version

| model_version | n | AUC | Brier | log loss | MAE (min) | first scored | last scored |
|---|---:|---:|---:|---:|---:|---|---|
| e2c2178@2026-11-22T11:25:36+00:00 | 2768 | 0.7065 | 0.1708 | 0.5207 | 16.1 | 2026-12-03T16:44:04+00:00 | 2026-12-10T05:07:43+00:00 |

Live confirmation that a newer model version is actually better takes weeks to accrue at this cron cadence — a version with few matured predictions here is not yet evidence either way.

Model versions in window: {'e2c2178@2026-11-22T11:25:36+00:00': 2768}
