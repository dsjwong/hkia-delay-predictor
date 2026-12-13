# M2 results — baselines vs XGBoost, time-based split

Generated 2026-12-13T17:42:08+00:00 from `data/features.parquet` (90603 rows incl. cancelled; 89869 departed rows with labels used for modelling; git `be592e0`).

## Split (by date, no shuffling)

|       | date_min   | date_max   |   n_rows |   n_dates |   delayed15_rate |   inbound_known_rate |
|:------|:-----------|:-----------|---------:|----------:|-----------------:|---------------------:|
| train | 2026-05-16 | 2026-10-10 |    63043 |       148 |           0.2564 |               0.2536 |
| val   | 2026-10-11 | 2026-10-26 |     6888 |        16 |           0.1552 |               0.2719 |
| test  | 2026-11-12 | 2026-12-13 |    13378 |        32 |           0.193  |               0.2684 |
| cal   | 2026-10-27 | 2026-11-11 |     6560 |        16 |           0.1332 |               0.2855 |

## Metrics (classification: P(delay > 15 min); regression: delay minutes)

Baseline A = train global rate / mean. Baseline B = airline x scheduled-hour mean from the train split only (fallback: airline mean, then global). `median_train` = predict the train median delay (MAE reference).

|                       |      auc |   logloss |    brier |    mae |
|:----------------------|---------:|----------:|---------:|-------:|
| A_global (val)        |   0.5    |    0.4615 |   0.1414 | 16.43  |
| B_airline_hour (val)  |   0.6702 |    0.4431 |   0.1343 | 15.77  |
| A_global (test)       |   0.5    |    0.5018 |   0.1598 | 16.043 |
| B_airline_hour (test) |   0.6081 |    0.5001 |   0.1573 | 15.886 |
| median_train (test)   | nan      |  nan      | nan      | 12.89  |
| XGB (val)             |   0.7245 |    0.388  |   0.1189 | 11.238 |
| XGB (test)            |   0.6986 |    0.4555 |   0.1442 | 12.897 |
| XGB_calibrated (test) |   0.6986 |    0.4498 |   0.1418 | 12.897 |

## Calibration on test (10 equal-width probability bins) — served, after the `platt` calibrator

|         |    n |   pred_mean |   obs_rate |
|:--------|-----:|------------:|-----------:|
| 0.0-0.1 | 3190 |       0.065 |      0.083 |
| 0.1-0.2 | 4476 |       0.148 |      0.141 |
| 0.2-0.3 | 2974 |       0.245 |      0.211 |
| 0.3-0.4 | 1358 |       0.344 |      0.289 |
| 0.4-0.5 |  698 |       0.444 |      0.405 |
| 0.5-0.6 |  393 |       0.549 |      0.514 |
| 0.6-0.7 |  205 |       0.643 |      0.6   |
| 0.7-0.8 |   65 |       0.738 |      0.662 |
| 0.8-0.9 |   18 |       0.829 |      0.833 |
| 0.9-1.0 |    1 |       0.914 |      1     |

## Reliability of the raw model on test (before calibration)

|         |    n |   pred_mean |   obs_rate |
|:--------|-----:|------------:|-----------:|
| 0.0-0.1 | 2553 |       0.067 |      0.078 |
| 0.1-0.2 | 4093 |       0.15  |      0.129 |
| 0.2-0.3 | 3061 |       0.247 |      0.189 |
| 0.3-0.4 | 1781 |       0.343 |      0.254 |
| 0.4-0.5 |  910 |       0.446 |      0.347 |
| 0.5-0.6 |  481 |       0.544 |      0.457 |
| 0.6-0.7 |  336 |       0.643 |      0.539 |
| 0.7-0.8 |  127 |       0.74  |      0.622 |
| 0.8-0.9 |   34 |       0.838 |      0.824 |
| 0.9-1.0 |    2 |       0.927 |      1     |

Calibrator fitted on the date-ordered calibration fold (2026-10-27..2026-11-11, 6560 rows; train < early-stop fold < calibration fold < test). Method chosen by blocked 4-fold out-of-fold log loss on that fold (identity 0.36314, platt 0.3624, isotonic 0.36433) -> **platt**. Served probabilities (`hkia.predict`) are calibrated; SHAP attributions stay on the raw booster. Test before -> after: {'auc': 0.6986, 'logloss': 0.4555, 'brier': 0.1442, 'mae': 12.897} -> {'auc': 0.6986, 'logloss': 0.4498, 'brier': 0.1418, 'mae': 12.897}.

## Feature importance (top 15 by gain) and permutation check on test (3 repeats)

|                            |   clf gain |   reg gain |   clf perm dAUC |   reg perm dMAE |
|:---------------------------|-----------:|-----------:|----------------:|----------------:|
| airline                    |       18.8 |     1543.2 |          0.0332 |          0.5874 |
| airline_prevday_mean_delay |       22.8 |     1723.4 |          0.0144 |          0.1274 |
| airline_sameday_mean_delay |            |            |          0.0021 |                 |
| airline_sameday_n          |            |            |          0.0013 |          0.057  |
| airport_sameday_mean_delay |       20.7 |     1446.6 |          0.0088 |          0.0697 |
| airport_sameday_n          |            |            |          0.0036 |          0.473  |
| ceiling_ft                 |            |     1763.8 |                 |                 |
| cong_pm30                  |            |            |                 |          0.0375 |
| cong_pm60                  |            |            |                 |          0.0517 |
| dest                       |       14.3 |     1153   |          0.0244 |          0.3104 |
| dest_region                |            |            |          0.0053 |          0.079  |
| dewp_c                     |            |            |          0.0015 |          0.0267 |
| inbound_lateness_min       |       30   |     1389.4 |          0.0104 |          0.0629 |
| inbound_sched_slack_min    |       15.8 |     1096.3 |          0.0024 |          0.0365 |
| msn_signal                 |       18.3 |     1779.5 |                 |                 |
| sched_dow                  |       12   |            |                 |                 |
| sched_hour                 |       19.6 |     1315.5 |                 |          0.0478 |
| sched_minute_of_day        |       16.9 |     1251.1 |          0.0114 |          0.3362 |
| tc_signal                  |       28.9 |     3072   |                 |                 |
| temp_c                     |       16.9 |     1415.4 |          0.0022 |                 |
| visib_sm                   |       19.3 |     1262   |                 |                 |
| wx_rain                    |      178.7 |     8017.9 |          0.0071 |                 |
| wx_ts                      |       42.8 |     4275.1 |          0.0024 |          0.0422 |

## Ablation — test AUC when a feature group is removed

| variant                  |   n_features |    auc |   logloss |   brier |     mae |
|:-------------------------|-------------:|-------:|----------:|--------:|--------:|
| full                     |           38 | 0.6986 |    0.4555 |  0.1442 |  12.897 |
| no_weather               |           24 | 0.6928 |    0.4541 |  0.1436 | nan     |
| no_rolling               |           32 | 0.6741 |    0.4636 |  0.1468 | nan     |
| no_inbound               |           33 | 0.6804 |    0.4659 |  0.1478 |  12.903 |
| no_weather_no_rolling    |           18 | 0.6517 |    0.4809 |  0.1539 | nan     |
| calendar+congestion only |            9 | 0.557  |    0.5049 |  0.1622 | nan     |

`mae` is fitted only for `full` and `no_inbound` (the two variants the inbound decision compares). **Leak rule for the inbound block:** link *existence* is rebuilt from scheduled departure times (`rotations --events sched`, so the pairing cannot depend on the label), and the link's *values* are gated at scheduled − 2 h — an inbound that went on blocks after that cutoff counts as unknown, exactly as it would at scoring time. **The ship decision is made at masked coverage:** every row here was trained and tested with `--inbound-dropout 0.25` applied to all three splits (inbound_known rate 0.2684 on test vs 0.3581 in the parquet), i.e. at the coverage deployment actually has, not the coverage the backfill has. The rows above are scored at the train-time test mask (seed 0 + 2); because one mask draw is itself a source of variance, the decision is taken on the mean over 5 independent test masks of the same two fitted models: ΔAUC 0.01688, ΔMAE -0.00636 min (full − no_inbound); 95 % CI on ΔAUC at test seed 0 [0.01184, 0.01995]. Gated in `scripts/inbound_gate.py`.

<!-- interpretation: hand-written, preserved by train.py -->
## Interpretation (hand-written, 2026-08-17; update 2026-10-29)

**Update 2026-10-29 — models refit, calibrator added.** Everything above this heading is regenerated by `train.py`; the bullets below were written against the 2026-08-17 model and are kept as written, so their numbers are *not* the current model's. The 2026-10-29 refit (117 train days to 2026-09-09 on 117 train days to 2026-09-09, test 2026-10-05..29, 10,785 flights, late rate 15.4 %) reaches AUC 0.709 vs 0.659 for the airline × hour baseline and MAE 11.7 vs 17.2 min (a constant median guess scores 12.7). Calibration: the raw booster was over-confident in the middle of the range (P 0.3–0.4 predicted 0.34, observed 0.28; P 0.5–0.6 predicted 0.55, observed 0.41); a Platt map fitted on the 2026-09-22..10-04 calibration fold fixes P 0.1–0.5 (e.g. 0.3–0.4: 0.34 vs 0.335 observed) but only trims P 0.5–0.6 (0.535 vs 0.43 observed, n = 70), and moves test log loss 0.3948 → 0.3932 — a small gain, because the raw scores were already close to calibrated below P = 0.3, where most flights sit. Above P = 0.6 the test window holds only 18-40 flights per bin: too few to say the top is fixed. `retrain.yml` repeats this weekly behind a non-inferiority gate (`scripts/retrain_gate.py`).

**Day-ahead check (the old one-off `inbound_gate.py` GATE-C failed).** Scored on the live schedule at 2026-10-29 22:59 HKT, the >12 h bucket (tomorrow, Fri 30 Oct) had mean P 0.249 for the refit vs 0.212 for the August model, +0.038 against GATE-C's +0.02 limit. That gate compares two models on one day, so it cannot say which is closer to the truth; a 7-day day-ahead backtest can. Each of 2026-10-22..28 was scored as of noon the day before (flights' actual times after that moment blanked, as live; same-day rolling stats empty, inbound unknown, latest METAR) with both models, n = 2,958 departures, observed late rate 18.5 %: refit mean P 0.203 / log loss 0.4518 / AUC 0.670 / MAE 16.2 min / 4 calls at P >= 0.7, August model 0.218 / 0.4582 / 0.658 / 16.8 min / 9 calls. So over that week the refit was closer to outcomes on every measure, the August model the more over-confident, and the 30 Oct jump is specific to that day's inputs (weather persistence terms and the empty same-day statistics move it) rather than a systematic day-ahead skew. One week is thin evidence and the live bucket is worth watching; the first two live weeks of the refit are the real test.

- **The model beats both baselines, but not by a lot.** On the held-out last two weeks (2026-08-03..16) XGBoost reaches AUC 0.661 vs 0.623 for the airline x hour baseline (B) and 0.5 for the global rate; log loss 0.575 vs 0.585 (B) vs 0.604 (A). For regression it gets MAE 16.6 min vs 18.5 (B) and 17.4 for the "predict the train median" constant. Delay minutes are heavy-tailed (median 7, mean 17), so beating the median by <1 minute is a modest win.
- **Airline and destination carry most of the signal** (largest permutation drop: airline -0.036 AUC, dest -0.030, then scheduled time-of-day). Congestion counts add little on their own (calendar+congestion only: AUC 0.595).
- **Weather is worth about +0.013 AUC / -0.009 log loss** (ablation: full 0.661 vs no_weather 0.648) in a test window with no typhoon. The train/val windows contain Severe Typhoon Noul (signal 8/9 on 25-26 Jul), where mean delay was 120-250 min under signal 8/9 vs 16 min otherwise, so `tc_signal`, `wx_rain`, `visib_sm` get high gain — but this is learned from a handful of days and the test set cannot confirm it. Treat "typhoon adds X min" claims as anecdotal until more storms are in the data.
- **The point-in-time rolling delay features do not help classification on test** (no_rolling AUC 0.664 vs 0.661) though they help log loss/Brier slightly. Same-day airport mean delay is the most useful of them; the airline prior-day mean is nearly noise. They are kept because they are cheap and legitimately available at scoring time.
- **Calibration**: reasonable in the 0.2-0.6 range; the model is under-confident in the lowest bins (predicts 0.07, observed 0.14) — expected because the val split (used for early stopping) was the typhoon fortnight (40% delayed) while train was 27%. Only ~1% of test flights get P > 0.7. Consider isotonic/Platt recalibration on a rolling window in M3.
- **Caveats**: only 93 days of data spanning one season; `sched_month` was deliberately excluded (it is a time proxy with 3 values). Everything here is departures only, passenger flights only, HKT scheduled times, METAR from the IEM archive (hourly, ~99.7% coverage) plus live aviationweather obs.
