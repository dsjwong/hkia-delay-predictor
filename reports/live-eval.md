# Live evaluation — predictions vs actuals

Generated 2026-12-12T09:29:23+00:00. Window: flights departed in the last 7 days; per flight, the last prediction written before its actual departure. Matured predictions: **2896**.

Dates 2026-12-05..2026-12-12; observed P(delay > 15) = 0.2769; median lead time between last score and departure = 340.1 min.

| predictor | AUC | Brier | log loss | MAE (min) |
|---|---|---|---|---|
| model | 0.6988 | 0.1833 | 0.549 | 17.37 |
| baseline_airline_hour | 0.6043 | 0.1952 | 0.5791 | 18.158 |
| naive_rate | 0.5 | 0.2002 | 0.59 | 16.369 |

Coverage: **2896 of 3213** departures in the window (90.1%) carry a prediction written before they left; the rest were never scored in time and are excluded. They are not a random sample — a flight the cron misses is usually one that departed shortly after being scheduled — so the observed late rate above is the rate among *scored* flights, a little higher than the airport's.

## Model minus airline × hour baseline

Paired bootstrap, 2,000 resamples over the 2896 matured flights.

| metric | delta | 95 % CI | separable from noise? |
|---|---:|---|---|
| auc | +0.0945 | [+0.0692, +0.1177] | **yes** |
| brier | -0.0119 | [-0.0184, -0.0052] | **yes** |
| logloss | -0.0301 | [-0.0456, -0.0142] | **yes** |
| mae | -0.79 | [-1.1706, -0.4103] | **yes** |

The model is separably better on: auc, brier, logloss, mae. A metric whose CI straddles 0 is a margin this window cannot distinguish from luck — it is reported, not claimed.

## Per day

| date | n | delayed > 15 | model AUC | baseline AUC | model Brier | model MAE | baseline MAE |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-12-05 † | 118 | 0.1525 | 0.7394 | 0.7019 | 0.1143 | 10.4 | 16.4 |
| 2026-12-06 | 447 | 0.1588 | 0.6681 | 0.6272 | 0.1260 | 11.6 | 15.2 |
| 2026-12-07 | 434 | 0.1935 | 0.6271 | 0.5844 | 0.1494 | 13.8 | 17.6 |
| 2026-12-08 | 422 | 0.2441 | 0.5956 | 0.6067 | 0.1915 | 15.8 | 16.8 |
| 2026-12-09 | 430 | 0.5442 | 0.6770 | 0.6624 | 0.2434 | 26.2 | 25.2 |
| 2026-12-10 | 425 | 0.2471 | 0.6097 | 0.6187 | 0.1950 | 18.8 | 16.4 |
| 2026-12-11 | 446 | 0.3386 | 0.6392 | 0.5801 | 0.2244 | 22.5 | 20.5 |
| 2026-12-12 † | 174 | 0.2069 | 0.6047 | 0.5845 | 0.1598 | 11.2 | 12.8 |

`†` = partial day (the rolling window starts and ends part-way through a day).

## By forecast horizon (minutes between the last score and the **scheduled** departure)

| horizon | n | delayed > 15 | model AUC | baseline AUC | model MAE |
|---|---:|---:|---:|---:|---:|
| after STD * | 65 | 0.8000 | 0.6982 | 0.4349 | 59.4 |
| < 30 min | 117 | 0.2650 | 0.7543 | 0.6017 | 14.0 |
| 30–120 min | 429 | 0.2401 | 0.7179 | 0.6195 | 15.7 |
| 2–12 h | 1967 | 0.2791 | 0.6893 | 0.5956 | 17.0 |
| > 12 h | 318 | 0.2107 | 0.6349 | 0.6245 | 14.8 |

`*` = thin bucket (< 100 flights — AUC standard error is large, treat as noise). The horizon is measured against the *timetable*, not the actual departure: `actual_ts - scored_at` would be a function of the delay itself (a flight is only ever scored 6 h before it leaves because it left 6 h late), so bucketing on it would stratify by the outcome. `after STD` = the last score was written after the scheduled time, i.e. the flight was already visibly running late.

## Calibration on live data (10 equal-width probability bins)

| bin | n | pred_mean | obs_rate |
|---|---:|---:|---:|
| 0.0-0.1 | 270 | 0.071 | 0.104 |
| 0.1-0.2 | 647 | 0.150 | 0.153 |
| 0.2-0.3 | 639 | 0.249 | 0.219 |
| 0.3-0.4 | 456 | 0.347 | 0.311 |
| 0.4-0.5 | 330 | 0.448 | 0.285 |
| 0.5-0.6 | 226 | 0.542 | 0.398 |
| 0.6-0.7 | 108 | 0.642 | 0.639 |
| 0.7-0.8 | 118 | 0.754 | 0.525 |
| 0.8-0.9 | 102 | 0.835 | 0.765 |

## Most confident correct calls

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| HB 320 | 2026-12-09 | HGB | NRT | 0.89 | 47.9 | 68 min |
| CX 598 | 2026-12-09 | CPA | KIX | 0.87 | 48.7 | 60 min |
| CX 536 | 2026-12-09 | CPA | NGO | 0.87 | 45.5 | 127 min |
| CX 520 | 2026-12-09 | CPA | NRT | 0.87 | 48.5 | 157 min |
| CX 111 | 2026-12-09 | CPA | SYD | 0.87 | 49.6 | 21 min |

That table is picked *after* the fact — it can only ever contain wins. The honest counterpart: of **all 221 calls published at P ≥ 70%**, 140 were actually more than 15 minutes late (63%).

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
| e2c2178@2026-11-22T11:25:36+00:00 | 2896 | 0.6988 | 0.1833 | 0.5490 | 17.4 | 2026-12-05T01:08:09+00:00 | 2026-12-11T10:58:58+00:00 |

Live confirmation that a newer model version is actually better takes weeks to accrue at this cron cadence — a version with few matured predictions here is not yet evidence either way.

Model versions in window: {'e2c2178@2026-11-22T11:25:36+00:00': 2896}
