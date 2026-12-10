# Live evaluation — predictions vs actuals

Generated 2026-12-10T07:36:25+00:00. Window: flights departed in the last 7 days; per flight, the last prediction written before its actual departure. Matured predictions: **2977**.

Dates 2026-12-03..2026-12-10; observed P(delay > 15) = 0.2442; median lead time between last score and departure = 354.4 min.

| predictor | AUC | Brier | log loss | MAE (min) |
|---|---|---|---|---|
| model | 0.7034 | 0.1654 | 0.5091 | 15.307 |
| baseline_airline_hour | 0.614 | 0.1793 | 0.5437 | 17.163 |
| naive_rate | 0.5 | 0.1846 | 0.5559 | 14.731 |

Coverage: **2977 of 3251** departures in the window (91.6%) carry a prediction written before they left; the rest were never scored in time and are excluded. They are not a random sample — a flight the cron misses is usually one that departed shortly after being scheduled — so the observed late rate above is the rate among *scored* flights, a little higher than the airport's.

## Model minus airline × hour baseline

Paired bootstrap, 2,000 resamples over the 2977 matured flights.

| metric | delta | 95 % CI | separable from noise? |
|---|---:|---|---|
| auc | +0.0894 | [+0.0662, +0.1133] | **yes** |
| brier | -0.0139 | [-0.0194, -0.0083] | **yes** |
| logloss | -0.0346 | [-0.0478, -0.0207] | **yes** |
| mae | -1.86 | [-2.1840, -1.5280] | **yes** |

The model is separably better on: auc, brier, logloss, mae. A metric whose CI straddles 0 is a margin this window cannot distinguish from luck — it is reported, not claimed.

## Per day

| date | n | delayed > 15 | model AUC | baseline AUC | model Brier | model MAE | baseline MAE |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-12-03 † | 166 | 0.2410 | 0.6543 | 0.6562 | 0.1679 | 18.7 | 19.6 |
| 2026-12-04 | 439 | 0.1663 | 0.6591 | 0.6186 | 0.1445 | 13.9 | 15.7 |
| 2026-12-05 | 435 | 0.1241 | 0.6881 | 0.6751 | 0.1157 | 10.6 | 13.8 |
| 2026-12-06 | 447 | 0.1588 | 0.6681 | 0.6272 | 0.1260 | 11.6 | 15.2 |
| 2026-12-07 | 434 | 0.1935 | 0.6271 | 0.5844 | 0.1494 | 13.8 | 17.6 |
| 2026-12-08 | 422 | 0.2441 | 0.5956 | 0.6067 | 0.1915 | 15.8 | 16.8 |
| 2026-12-09 | 430 | 0.5442 | 0.6770 | 0.6624 | 0.2434 | 26.2 | 25.2 |
| 2026-12-10 † | 204 | 0.3333 | 0.6347 | 0.6055 | 0.2157 | 13.1 | 12.8 |

`†` = partial day (the rolling window starts and ends part-way through a day).

## By forecast horizon (minutes between the last score and the **scheduled** departure)

| horizon | n | delayed > 15 | model AUC | baseline AUC | model MAE |
|---|---:|---:|---:|---:|---:|
| after STD * | 64 | 0.8125 | 0.6923 | 0.4599 | 48.0 |
| < 30 min | 142 | 0.2113 | 0.7440 | 0.6122 | 10.4 |
| 30–120 min | 443 | 0.2212 | 0.7059 | 0.6044 | 14.3 |
| 2–12 h | 1907 | 0.2470 | 0.7055 | 0.6125 | 14.5 |
| > 12 h | 421 | 0.1805 | 0.6466 | 0.6534 | 16.7 |

`*` = thin bucket (< 100 flights — AUC standard error is large, treat as noise). The horizon is measured against the *timetable*, not the actual departure: `actual_ts - scored_at` would be a function of the delay itself (a flight is only ever scored 6 h before it leaves because it left 6 h late), so bucketing on it would stratify by the outcome. `after STD` = the last score was written after the scheduled time, i.e. the flight was already visibly running late.

## Calibration on live data (10 equal-width probability bins)

| bin | n | pred_mean | obs_rate |
|---|---:|---:|---:|
| 0.0-0.1 | 329 | 0.072 | 0.100 |
| 0.1-0.2 | 807 | 0.149 | 0.149 |
| 0.2-0.3 | 741 | 0.249 | 0.186 |
| 0.3-0.4 | 519 | 0.344 | 0.289 |
| 0.4-0.5 | 240 | 0.443 | 0.333 |
| 0.5-0.6 | 74 | 0.540 | 0.378 |
| 0.6-0.7 | 59 | 0.648 | 0.712 |
| 0.7-0.8 | 108 | 0.755 | 0.556 |
| 0.8-0.9 | 100 | 0.835 | 0.760 |

## Most confident correct calls

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| HB 320 | 2026-12-09 | HGB | NRT | 0.89 | 47.9 | 68 min |
| CX 598 | 2026-12-09 | CPA | KIX | 0.87 | 48.7 | 60 min |
| CX 536 | 2026-12-09 | CPA | NGO | 0.87 | 45.5 | 127 min |
| CX 520 | 2026-12-09 | CPA | NRT | 0.87 | 48.5 | 157 min |
| CX 111 | 2026-12-09 | CPA | SYD | 0.87 | 49.6 | 21 min |

That table is picked *after* the fact — it can only ever contain wins. The honest counterpart: of **all 208 calls published at P ≥ 70%**, 136 were actually more than 15 minutes late (65%).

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
| e2c2178@2026-11-22T11:25:36+00:00 | 2977 | 0.7034 | 0.1654 | 0.5091 | 15.3 | 2026-12-01T16:48:38+00:00 | 2026-12-09T14:09:58+00:00 |

Live confirmation that a newer model version is actually better takes weeks to accrue at this cron cadence — a version with few matured predictions here is not yet evidence either way.

Model versions in window: {'e2c2178@2026-11-22T11:25:36+00:00': 2977}
