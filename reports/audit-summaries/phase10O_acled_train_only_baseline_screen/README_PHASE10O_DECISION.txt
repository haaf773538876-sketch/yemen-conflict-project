PHASE 10O — ACLED-NATIVE TRAIN-ONLY BASELINE SCREEN

Source target-origin rows: $PROJECT_ROOT/reports/phase10N_acled_native_weekly_target_audit/run_20261025_235412/phase10n_acled_target_origin_rows_DO_NOT_USE_AS_TRAINING.csv
Target: ACLED events over the next four Saturday-start weeks.
Primary lag scenario: 2 weeks (hypothetical only; publication latency NOT verified).
Train screen: earliest 60% eligible origins per lag.
Rolling OOF: 5 folds x 40 origins; gap=4 origins.
Later origins are reserved, not scored. No final/validation holdout outcomes are used in this phase.

Primary-lag pooled OOF metrics:
                             method   n        mae       rmse        r2  mean_prediction_minus_actual
         last4_persistence_baseline 200 108.245000 133.298781  0.230695                      5.775000
           trailing13_mean_baseline 200 108.187692 131.813724  0.247741                      7.811538
blend_last4_and_trailing13_baseline 200 103.534423 126.298409  0.309375                      6.793269
      training_target_mean_baseline 200 161.888959 190.109371 -0.564780                    -78.385696
                ridge_fixed_alpha10 200 129.283899 167.326038 -0.212197                    -67.229197
                random_forest_fixed 200 153.248067 190.300467 -0.567928                    -71.350954

Validation checks:
{'PASS': 13}

Not an operational forecast. No canonical model-ready file is created/overwritten.