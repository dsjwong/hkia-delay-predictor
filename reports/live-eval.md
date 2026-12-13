# Live evaluation — predictions vs actuals

Generated 2026-12-13T07:31:55+00:00. Window: flights departed in the last 7 days; per flight, the last prediction written before its actual departure. Matured predictions: **2811**.

Dates 2026-12-06..2026-12-13; observed P(delay > 15) = 0.2825; median lead time between last score and departure = 370.7 min.

| predictor | AUC | Brier | log loss | MAE (min) |
|---|---|---|---|---|
| model | 0.6932 | 0.1869 | 0.5574 | 17.965 |
| baseline_airline_hour | 0.6065 | 0.1972 | 0.583 | 18.5 |
| naive_rate | 0.5 | 0.2027 | 0.5953 | 16.891 |

Coverage: **2811 of 3079** departures in the window (91.3%) carry a prediction written before they left; the rest were never scored in time and are excluded. They are not a random sample — a flight the cron misses is usually one that departed shortly after being scheduled — so the observed late rate above is the rate among *scored* flights, a little higher than the airport's.

## Model minus airline × hour baseline

Paired bootstrap, 2,000 resamples over the 2811 matured flights.

| metric | delta | 95 % CI | separable from noise? |
|---|---:|---|---|
| auc | +0.0867 | [+0.0632, +0.1117] | **yes** |
| brier | -0.0103 | [-0.0175, -0.0038] | **yes** |
| logloss | -0.0256 | [-0.0427, -0.0101] | **yes** |
| mae | -0.54 | [-0.9113, -0.1759] | **yes** |

The model is separably better on: auc, brier, logloss, mae. A metric whose CI straddles 0 is a margin this window cannot distinguish from luck — it is reported, not claimed.

## Per day

| date | n | delayed > 15 | model AUC | baseline AUC | model Brier | model MAE | baseline MAE |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-12-06 † | 179 | 0.1564 | 0.7176 | 0.6552 | 0.1199 | 11.2 | 16.8 |
| 2026-12-07 | 434 | 0.1935 | 0.6271 | 0.5844 | 0.1494 | 13.8 | 17.6 |
| 2026-12-08 | 422 | 0.2441 | 0.5956 | 0.6067 | 0.1915 | 15.8 | 16.8 |
| 2026-12-09 | 430 | 0.5442 | 0.6770 | 0.6624 | 0.2434 | 26.2 | 25.2 |
| 2026-12-10 | 425 | 0.2471 | 0.6097 | 0.6187 | 0.1950 | 18.8 | 16.4 |
| 2026-12-11 | 446 | 0.3386 | 0.6392 | 0.5801 | 0.2244 | 22.5 | 20.5 |
| 2026-12-12 | 438 | 0.1781 | 0.7081 | 0.6625 | 0.1428 | 13.8 | 15.6 |
| 2026-12-13 *† | 37 | 0.2973 | 0.5997 | 0.6906 | 0.2208 | 13.3 | 13.3 |

`*` = thin day (< 100 flights — AUC standard error is large, treat as noise). `†` = partial day (the rolling window starts and ends part-way through a day).

## By forecast horizon (minutes between the last score and the **scheduled** departure)

| horizon | n | delayed > 15 | model AUC | baseline AUC | model MAE |
|---|---:|---:|---:|---:|---:|
| after STD * | 59 | 0.7966 | 0.7074 | 0.4512 | 59.6 |
| < 30 min | 104 | 0.2692 | 0.7975 | 0.6678 | 14.4 |
| 30–120 min | 399 | 0.2231 | 0.7002 | 0.6031 | 16.3 |
| 2–12 h | 1896 | 0.2932 | 0.6757 | 0.5930 | 17.9 |
| > 12 h | 353 | 0.2096 | 0.6310 | 0.6154 | 14.2 |

`*` = thin bucket (< 100 flights — AUC standard error is large, treat as noise). The horizon is measured against the *timetable*, not the actual departure: `actual_ts - scored_at` would be a function of the delay itself (a flight is only ever scored 6 h before it leaves because it left 6 h late), so bucketing on it would stratify by the outcome. `after STD` = the last score was written after the scheduled time, i.e. the flight was already visibly running late.

## Calibration on live data (10 equal-width probability bins)

| bin | n | pred_mean | obs_rate |
|---|---:|---:|---:|
| 0.0-0.1 | 201 | 0.072 | 0.100 |
| 0.1-0.2 | 575 | 0.151 | 0.155 |
| 0.2-0.3 | 619 | 0.250 | 0.223 |
| 0.3-0.4 | 495 | 0.348 | 0.281 |
| 0.4-0.5 | 360 | 0.447 | 0.297 |
| 0.5-0.6 | 230 | 0.542 | 0.391 |
| 0.6-0.7 | 109 | 0.642 | 0.633 |
| 0.7-0.8 | 120 | 0.753 | 0.533 |
| 0.8-0.9 | 102 | 0.835 | 0.765 |

## Most confident correct calls

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| HB 320 | 2026-12-09 | HGB | NRT | 0.89 | 47.9 | 68 min |
| CX 598 | 2026-12-09 | CPA | KIX | 0.87 | 48.7 | 60 min |
| CX 536 | 2026-12-09 | CPA | NGO | 0.87 | 45.5 | 127 min |
| CX 520 | 2026-12-09 | CPA | NRT | 0.87 | 48.5 | 157 min |
| CX 111 | 2026-12-09 | CPA | SYD | 0.87 | 49.6 | 21 min |

That table is picked *after* the fact — it can only ever contain wins. The honest counterpart: of **all 223 calls published at P ≥ 70%**, 142 were actually more than 15 minutes late (64%).

## Biggest misses

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| UO 618 | 2026-12-07 | HKE | ICN | 0.02 | -5.7 | 21 min |
| UO 704 | 2026-12-07 | HKE | BKK | 0.03 | -0.2 | 20 min |
| HU 706 | 2026-12-12 | CHH | HAK | 0.05 | 0.7 | 31 min |
| CX 135 | 2026-12-09 | CPA | MEL | 0.87 | 48.0 | 3 min |
| CX 797 | 2026-12-09 | CPA | CGK | 0.87 | 53.8 | 7 min |

## By model version

| model_version | n | AUC | Brier | log loss | MAE (min) | first scored | last scored |
|---|---:|---:|---:|---:|---:|---|---|
| e2c2178@2026-11-22T11:25:36+00:00 | 2811 | 0.6932 | 0.1869 | 0.5574 | 18.0 | 2026-12-05T18:15:36+00:00 | 2026-12-12T03:56:47+00:00 |

Live confirmation that a newer model version is actually better takes weeks to accrue at this cron cadence — a version with few matured predictions here is not yet evidence either way.

Model versions in window: {'e2c2178@2026-11-22T11:25:36+00:00': 2811}
