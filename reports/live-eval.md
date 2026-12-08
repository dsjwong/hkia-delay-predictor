# Live evaluation — predictions vs actuals

Generated 2026-12-08T06:05:56+00:00. Window: flights departed in the last 7 days; per flight, the last prediction written before its actual departure. Matured predictions: **2969**.

Dates 2026-12-01..2026-12-08; observed P(delay > 15) = 0.1745; median lead time between last score and departure = 453.9 min.

| predictor | AUC | Brier | log loss | MAE (min) |
|---|---|---|---|---|
| model | 0.6582 | 0.1382 | 0.4444 | 13.755 |
| baseline_airline_hour | 0.6203 | 0.1487 | 0.4743 | 16.56 |
| naive_rate | 0.5 | 0.144 | 0.4629 | 12.439 |

Coverage: **2969 of 3209** departures in the window (92.5%) carry a prediction written before they left; the rest were never scored in time and are excluded. They are not a random sample — a flight the cron misses is usually one that departed shortly after being scheduled — so the observed late rate above is the rate among *scored* flights, a little higher than the airport's.

## Model minus airline × hour baseline

Paired bootstrap, 2,000 resamples over the 2969 matured flights.

| metric | delta | 95 % CI | separable from noise? |
|---|---:|---|---|
| auc | +0.0379 | [+0.0141, +0.0629] | **yes** |
| brier | -0.0105 | [-0.0136, -0.0074] | **yes** |
| logloss | -0.0299 | [-0.0389, -0.0213] | **yes** |
| mae | -2.81 | [-3.0476, -2.5678] | **yes** |

The model is separably better on: auc, brier, logloss, mae. A metric whose CI straddles 0 is a margin this window cannot distinguish from luck — it is reported, not claimed.

## Per day

| date | n | delayed > 15 | model AUC | baseline AUC | model Brier | model MAE | baseline MAE |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-12-01 † | 193 | 0.1762 | 0.7371 | 0.5840 | 0.1308 | 17.6 | 21.0 |
| 2026-12-02 | 403 | 0.1315 | 0.6332 | 0.6188 | 0.1134 | 14.5 | 18.4 |
| 2026-12-03 | 428 | 0.2220 | 0.6700 | 0.6478 | 0.1590 | 16.0 | 17.0 |
| 2026-12-04 | 439 | 0.1663 | 0.6591 | 0.6186 | 0.1445 | 13.9 | 15.7 |
| 2026-12-05 | 435 | 0.1241 | 0.6881 | 0.6751 | 0.1157 | 10.6 | 13.8 |
| 2026-12-06 | 447 | 0.1588 | 0.6681 | 0.6272 | 0.1260 | 11.6 | 15.2 |
| 2026-12-07 | 434 | 0.1935 | 0.6271 | 0.5844 | 0.1494 | 13.8 | 17.6 |
| 2026-12-08 † | 190 | 0.2842 | 0.6776 | 0.6325 | 0.1913 | 15.3 | 16.3 |

`†` = partial day (the rolling window starts and ends part-way through a day).

## By forecast horizon (minutes between the last score and the **scheduled** departure)

| horizon | n | delayed > 15 | model AUC | baseline AUC | model MAE |
|---|---:|---:|---:|---:|---:|
| after STD * | 33 | 0.6364 | 0.4881 | 0.2897 | 54.0 |
| < 30 min | 110 | 0.1364 | 0.5867 | 0.5589 | 8.1 |
| 30–120 min | 343 | 0.1837 | 0.6694 | 0.6088 | 12.5 |
| 2–12 h | 1718 | 0.1723 | 0.6783 | 0.6392 | 12.5 |
| > 12 h | 765 | 0.1608 | 0.6469 | 0.6282 | 16.1 |

`*` = thin bucket (< 100 flights — AUC standard error is large, treat as noise). The horizon is measured against the *timetable*, not the actual departure: `actual_ts - scored_at` would be a function of the delay itself (a flight is only ever scored 6 h before it leaves because it left 6 h late), so bucketing on it would stratify by the outcome. `after STD` = the last score was written after the scheduled time, i.e. the flight was already visibly running late.

## Calibration on live data (10 equal-width probability bins)

| bin | n | pred_mean | obs_rate |
|---|---:|---:|---:|
| 0.0-0.1 | 517 | 0.070 | 0.085 |
| 0.1-0.2 | 986 | 0.149 | 0.126 |
| 0.2-0.3 | 855 | 0.248 | 0.181 |
| 0.3-0.4 | 441 | 0.342 | 0.286 |
| 0.4-0.5 | 144 | 0.436 | 0.361 |
| 0.5-0.6 * | 16 | 0.543 | 0.562 |
| 0.6-0.7 * | 9 | 0.637 | 0.778 |
| 0.8-0.9 * | 1 | 0.808 | 1.000 |

`*` = fewer than 30 flights in the bin: the observed rate moves by 1/n per flight, so these points wander a long way on their own.

## Most confident correct calls

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| RA 410 | 2026-12-01 | RNA | KTM | 0.81 | 47.0 | 99 min |
| LX 139 | 2026-12-06 | SWR | ZRH | 0.69 | 25.2 | 23 min |
| LX 139 | 2026-12-03 | SWR | ZRH | 0.67 | 27.6 | 44 min |
| LX 139 | 2026-12-07 | SWR | ZRH | 0.65 | 20.6 | 23 min |
| VJ 877 | 2026-12-05 | VJC | SGN | 0.64 | 29.2 | 44 min |

That table is picked *after* the fact — it can only ever contain wins. The honest counterpart: of **all 1 calls published at P ≥ 70%**, 1 were actually more than 15 minutes late (100%).

## Biggest misses

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| UO 618 | 2026-12-07 | HKE | ICN | 0.02 | -5.7 | 21 min |
| UO 704 | 2026-12-07 | HKE | BKK | 0.03 | -0.2 | 20 min |
| HU 706 | 2026-12-05 | CHH | HAK | 0.04 | -4.7 | 19 min |
| LX 139 | 2026-12-04 | SWR | ZRH | 0.63 | 29.1 | 3 min |
| VJ 985 | 2026-12-01 | VJC | PQC | 0.62 | 31.2 | 9 min |

## By model version

| model_version | n | AUC | Brier | log loss | MAE (min) | first scored | last scored |
|---|---:|---:|---:|---:|---:|---|---|
| e2c2178@2026-11-22T11:25:36+00:00 | 2969 | 0.6582 | 0.1382 | 0.4444 | 13.8 | 2026-11-30T11:57:56+00:00 | 2026-12-07T15:53:21+00:00 |

Live confirmation that a newer model version is actually better takes weeks to accrue at this cron cadence — a version with few matured predictions here is not yet evidence either way.

Model versions in window: {'e2c2178@2026-11-22T11:25:36+00:00': 2969}
