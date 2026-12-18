# Live evaluation — predictions vs actuals

Generated 2026-12-18T21:55:38+00:00. Window: flights departed in the last 7 days; per flight, the last prediction written before its actual departure. Matured predictions: **3120**.

Dates 2026-12-12..2026-12-19; observed P(delay > 15) = 0.1984; median lead time between last score and departure = 310.4 min.

| predictor | AUC | Brier | log loss | MAE (min) |
|---|---|---|---|---|
| model | 0.6397 | 0.159 | 0.4949 | 15.028 |
| baseline_airline_hour | 0.6117 | 0.159 | 0.5111 | 15.22 |
| naive_rate | 0.5 | 0.159 | 0.4982 | 12.445 |

Coverage: **3120 of 3159** departures in the window (98.8%) carry a prediction written before they left; the rest were never scored in time and are excluded. They are not a random sample — a flight the cron misses is usually one that departed shortly after being scheduled — so the observed late rate above is the rate among *scored* flights, a little higher than the airport's.

## Model minus airline × hour baseline

Paired bootstrap, 2,000 resamples over the 3120 matured flights.

| metric | delta | 95 % CI | separable from noise? |
|---|---:|---|---|
| auc | +0.0280 | [+0.0052, +0.0516] | **yes** |
| brier | +0.0000 | [-0.0035, +0.0035] | no — CI straddles 0 |
| logloss | -0.0162 | [-0.0367, +0.0011] | no — CI straddles 0 |
| mae | -0.19 | [-0.4632, +0.0795] | no — CI straddles 0 |

The model is separably better on: auc. A metric whose CI straddles 0 is a margin this window cannot distinguish from luck — it is reported, not claimed.

## Per day

| date | n | delayed > 15 | model AUC | baseline AUC | model Brier | model MAE | baseline MAE |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-12-12 † | 399 | 0.1880 | 0.6964 | 0.6420 | 0.1490 | 14.1 | 15.7 |
| 2026-12-13 | 449 | 0.3163 | 0.6427 | 0.6595 | 0.2080 | 19.7 | 17.4 |
| 2026-12-14 | 446 | 0.1861 | 0.5778 | 0.5514 | 0.1678 | 16.4 | 15.1 |
| 2026-12-15 | 430 | 0.1488 | 0.6104 | 0.6072 | 0.1274 | 11.7 | 13.7 |
| 2026-12-16 | 438 | 0.1712 | 0.5814 | 0.6361 | 0.1457 | 13.0 | 14.6 |
| 2026-12-17 | 450 | 0.1578 | 0.6097 | 0.6159 | 0.1373 | 12.4 | 15.6 |
| 2026-12-18 | 467 | 0.2099 | 0.6329 | 0.5948 | 0.1704 | 18.0 | 14.8 |
| 2026-12-19 *† | 41 | 0.2683 | 0.5697 | 0.6106 | 0.2056 | 10.2 | 10.7 |

`*` = thin day (< 100 flights — AUC standard error is large, treat as noise). `†` = partial day (the rolling window starts and ends part-way through a day).

## By forecast horizon (minutes between the last score and the **scheduled** departure)

| horizon | n | delayed > 15 | model AUC | baseline AUC | model MAE |
|---|---:|---:|---:|---:|---:|
| after STD * | 46 | 0.6087 | 0.6111 | 0.7024 | 46.0 |
| < 30 min | 144 | 0.1875 | 0.5738 | 0.6168 | 15.3 |
| 30–120 min | 518 | 0.1815 | 0.6388 | 0.5673 | 12.4 |
| 2–12 h | 1755 | 0.2097 | 0.6478 | 0.6221 | 16.2 |
| > 12 h | 657 | 0.1553 | 0.6085 | 0.5852 | 11.8 |

`*` = thin bucket (< 100 flights — AUC standard error is large, treat as noise). The horizon is measured against the *timetable*, not the actual departure: `actual_ts - scored_at` would be a function of the delay itself (a flight is only ever scored 6 h before it leaves because it left 6 h late), so bucketing on it would stratify by the outcome. `after STD` = the last score was written after the scheduled time, i.e. the flight was already visibly running late.

## Calibration on live data (10 equal-width probability bins)

| bin | n | pred_mean | obs_rate |
|---|---:|---:|---:|
| 0.0-0.1 | 336 | 0.070 | 0.107 |
| 0.1-0.2 | 816 | 0.153 | 0.134 |
| 0.2-0.3 | 795 | 0.248 | 0.182 |
| 0.3-0.4 | 623 | 0.345 | 0.207 |
| 0.4-0.5 | 360 | 0.441 | 0.317 |
| 0.5-0.6 | 137 | 0.542 | 0.409 |
| 0.6-0.7 | 37 | 0.641 | 0.514 |
| 0.7-0.8 * | 13 | 0.764 | 0.615 |
| 0.8-0.9 * | 3 | 0.829 | 1.000 |

`*` = fewer than 30 flights in the bin: the observed rate moves by 1/n per flight, so these points wander a long way on their own.

## Most confident correct calls

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| RA 410 | 2026-12-15 | RNA | KTM | 0.86 | 68.8 | 111 min |
| LX 139 | 2026-12-13 | SWR | ZRH | 0.82 | 34.4 | 22 min |
| VJ 877 | 2026-12-13 | VJC | SGN | 0.81 | 43.4 | 152 min |
| JX 236 | 2026-12-13 | SJX | TPE | 0.80 | 36.5 | 40 min |
| TG 639 | 2026-12-13 | THA | BKK | 0.79 | 33.2 | 48 min |

That table is picked *after* the fact — it can only ever contain wins. The honest counterpart: of **all 16 calls published at P ≥ 70%**, 11 were actually more than 15 minutes late (69%).

## Biggest misses

| flight | date | airline | dest | P(delay > 15) | predicted min | actual delay |
|---|---|---|---|---:|---:|---:|
| UO 854 | 2026-12-16 | HKE | NRT | 0.04 | -5.6 | 66 min |
| TW 640 | 2026-12-15 | TWB | PUS | 0.05 | 0.7 | 29 min |
| CA 118 | 2026-12-15 | CCA | PEK | 0.05 | 5.4 | 27 min |
| QF 128 | 2026-12-13 | QFA | SYD | 0.79 | 37.6 | 15 min |
| LX 139 | 2026-12-18 | SWR | ZRH | 0.79 | 43.1 | 11 min |

## By model version

| model_version | n | AUC | Brier | log loss | MAE (min) | first scored | last scored |
|---|---:|---:|---:|---:|---:|---|---|
| be592e0@2026-12-13T17:42:08+00:00 | 2212 | 0.6096 | 0.1501 | 0.4747 | 14.2 | 2026-12-13T23:56:56+00:00 | 2026-12-18T15:53:44+00:00 |
| e2c2178@2026-11-22T11:25:36+00:00 | 908 | 0.6712 | 0.1808 | 0.5443 | 16.9 | 2026-12-10T21:06:50+00:00 | 2026-12-13T08:01:55+00:00 |

Live confirmation that a newer model version is actually better takes weeks to accrue at this cron cadence — a version with few matured predictions here is not yet evidence either way.

Model versions in window: {'be592e0@2026-12-13T17:42:08+00:00': 2212, 'e2c2178@2026-11-22T11:25:36+00:00': 908}
