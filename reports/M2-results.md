# M2 results — baselines vs XGBoost, time-based split

Generated 2026-12-27T10:17:08+00:00 from `data/features.parquet` (97004 rows incl. cancelled; 96265 departed rows with labels used for modelling; git `af094b7`).

## Split (by date, no shuffling)

|       | date_min   | date_max   |   n_rows |   n_dates |   delayed15_rate |   inbound_known_rate |
|:------|:-----------|:-----------|---------:|----------:|-----------------:|---------------------:|
| train | 2026-05-16 | 2026-10-20 |    67384 |       158 |           0.2484 |               0.255  |
| val   | 2026-10-21 | 2026-11-06 |     7092 |        17 |           0.1548 |               0.2783 |
| test  | 2026-11-24 | 2026-12-27 |    14797 |        34 |           0.2067 |               0.2565 |
| cal   | 2026-11-07 | 2026-11-23 |     6992 |        17 |           0.1565 |               0.2747 |

## Metrics (classification: P(delay > 15 min); regression: delay minutes)

Baseline A = train global rate / mean. Baseline B = airline x scheduled-hour mean from the train split only (fallback: airline mean, then global). `median_train` = predict the train median delay (MAE reference).

|                       |      auc |   logloss |    brier |    mae |
|:----------------------|---------:|----------:|---------:|-------:|
| A_global (val)        |   0.5    |    0.457  |   0.1396 | 15.857 |
| B_airline_hour (val)  |   0.646  |    0.4508 |   0.1351 | 15.425 |
| A_global (test)       |   0.5    |    0.5144 |   0.1657 | 15.917 |
| B_airline_hour (test) |   0.615  |    0.5185 |   0.1621 | 15.745 |
| median_train (test)   | nan      |  nan      | nan      | 13.304 |
| XGB (val)             |   0.7042 |    0.3946 |   0.1202 | 11.221 |
| XGB (test)            |   0.68   |    0.4812 |   0.1543 | 13.871 |
| XGB_calibrated (test) |   0.68   |    0.4736 |   0.1509 | 13.871 |

## Calibration on test (10 equal-width probability bins) — served, after the `platt` calibrator

|         |    n |   pred_mean |   obs_rate |
|:--------|-----:|------------:|-----------:|
| 0.0-0.1 | 2724 |       0.07  |      0.098 |
| 0.1-0.2 | 5560 |       0.149 |      0.146 |
| 0.2-0.3 | 3723 |       0.243 |      0.232 |
| 0.3-0.4 | 1626 |       0.344 |      0.327 |
| 0.4-0.5 |  739 |       0.443 |      0.449 |
| 0.5-0.6 |  317 |       0.541 |      0.549 |
| 0.6-0.7 |   87 |       0.636 |      0.69  |
| 0.7-0.8 |   19 |       0.726 |      0.842 |
| 0.8-0.9 |    2 |       0.819 |      1     |

## Reliability of the raw model on test (before calibration)

|         |    n |   pred_mean |   obs_rate |
|:--------|-----:|------------:|-----------:|
| 0.0-0.1 | 2293 |       0.069 |      0.094 |
| 0.1-0.2 | 4348 |       0.15  |      0.135 |
| 0.2-0.3 | 3691 |       0.247 |      0.192 |
| 0.3-0.4 | 2131 |       0.345 |      0.263 |
| 0.4-0.5 | 1191 |       0.447 |      0.345 |
| 0.5-0.6 |  651 |       0.544 |      0.438 |
| 0.6-0.7 |  352 |       0.643 |      0.537 |
| 0.7-0.8 |  116 |       0.738 |      0.672 |
| 0.8-0.9 |   22 |       0.827 |      0.864 |
| 0.9-1.0 |    2 |       0.901 |      1     |

Calibrator fitted on the date-ordered calibration fold (2026-11-07..2026-11-23, 6992 rows; train < early-stop fold < calibration fold < test). Method chosen by blocked 4-fold out-of-fold log loss on that fold (identity 0.40707, platt 0.40409, isotonic 0.4064) -> **platt**. Served probabilities (`hkia.predict`) are calibrated; SHAP attributions stay on the raw booster. Test before -> after: {'auc': 0.68, 'logloss': 0.4812, 'brier': 0.1543, 'mae': 13.871} -> {'auc': 0.68, 'logloss': 0.4736, 'brier': 0.1509, 'mae': 13.871}.

## Feature importance (top 15 by gain) and permutation check on test (3 repeats)

|                            |   clf gain |   reg gain |   clf perm dAUC |   reg perm dMAE |
|:---------------------------|-----------:|-----------:|----------------:|----------------:|
| airline                    |       21.6 |     1961.9 |          0.036  |          0.6186 |
| airline_prevday_mean_delay |       31.2 |     2407.7 |          0.0142 |          0.14   |
| airline_sameday_mean_delay |            |            |          0.0025 |          0.0254 |
| airline_sameday_n          |            |            |                 |          0.04   |
| airport_sameday_mean_delay |       27.3 |     1979.7 |          0.0097 |          0.099  |
| airport_sameday_n          |            |            |          0.0028 |          0.2843 |
| ceiling_ft                 |            |     2053.1 |                 |                 |
| cong_pm30                  |            |            |                 |          0.0249 |
| cong_pm60                  |            |            |                 |          0.0401 |
| dest                       |       16   |     1391.8 |          0.0223 |          0.275  |
| dest_region                |            |            |          0.0053 |          0.0625 |
| dewp_c                     |       15.5 |            |          0.0012 |          0.0334 |
| inbound_actual_slack_min   |            |            |          0.0011 |                 |
| inbound_lateness_min       |       40.7 |     1766.8 |          0.0084 |          0.0579 |
| inbound_sched_slack_min    |       22.7 |     1449.5 |          0.0023 |                 |
| msn_signal                 |       19.2 |     1891.6 |                 |                 |
| sched_hour                 |       19.2 |     1463.6 |                 |                 |
| sched_minute_of_day        |       19.9 |     1461   |          0.012  |          0.2225 |
| tc_signal                  |       30.2 |     3431.2 |                 |                 |
| temp_c                     |       20   |     1857.3 |          0.0019 |          0.0345 |
| visib_sm                   |       18.9 |     1305   |                 |                 |
| wx_rain                    |      190.1 |     9966.8 |          0.0073 |                 |
| wx_ts                      |       45.1 |     4442.4 |          0.0029 |          0.0404 |

## Ablation — test AUC when a feature group is removed

| variant                  |   n_features |    auc |   logloss |   brier |     mae |
|:-------------------------|-------------:|-------:|----------:|--------:|--------:|
| full                     |           38 | 0.68   |    0.4812 |  0.1543 |  13.871 |
| no_weather               |           24 | 0.678  |    0.4783 |  0.1531 | nan     |
| no_rolling               |           32 | 0.6582 |    0.4885 |  0.1564 | nan     |
| no_inbound               |           33 | 0.6663 |    0.4905 |  0.1576 |  13.744 |
| no_weather_no_rolling    |           18 | 0.642  |    0.4982 |  0.161  | nan     |
| calendar+congestion only |            9 | 0.5515 |    0.5149 |  0.1663 | nan     |

`mae` is fitted only for `full` and `no_inbound` (the two variants the inbound decision compares). **Leak rule for the inbound block:** link *existence* is rebuilt from scheduled departure times (`rotations --events sched`, so the pairing cannot depend on the label), and the link's *values* are gated at scheduled − 2 h — an inbound that went on blocks after that cutoff counts as unknown, exactly as it would at scoring time. **The ship decision is made at masked coverage:** every row here was trained and tested with `--inbound-dropout 0.25` applied to all three splits (inbound_known rate 0.2565 on test vs 0.3447 in the parquet), i.e. at the coverage deployment actually has, not the coverage the backfill has. The rows above are scored at the train-time test mask (seed 0 + 2); because one mask draw is itself a source of variance, the decision is taken on the mean over 5 independent test masks of the same two fitted models: ΔAUC 0.01312, ΔMAE 0.13344 min (full − no_inbound); 95 % CI on ΔAUC at test seed 0 [0.0097, 0.01787]. Gated in `scripts/inbound_gate.py`.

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
