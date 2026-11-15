PHASE 10C — BASELINE MODEL TRAINING RESULTS

STATUS
- Labeled origins used: 567
- Training origins: 359 (2015-01-19 to 2021-11-29)
- Validation origins: 100 (2022-01-03 to 2023-11-27)
- Final-test origins: 100 (2024-01-01 to 2025-11-24)
- Embargo origins excluded: 8
- Input feature count: 26
- Selected method by validation only: last4_persistence_baseline
- Validation selection reason: No learned candidate improved validation MAE over the best predefined simple baseline; retain the baseline rather than claim model lift.
- Validation checks: 14 PASS; 0 FAIL

TARGET
Predict UCDP GED event-record total in the four complete weeks after forecast-origin week t.
This is broad organized-violence event intensity, not an airstrike-specific target or causal measure.

MODEL SELECTION AND EVALUATION
- Fixed candidates: training mean, last-four-week persistence, Ridge regression, Random Forest.
- Models are fitted on training only for validation comparison.
- Method selection is based only on validation MAE; no hyperparameter search is performed.
- If a learned model wins on validation, it is refitted on train+validation and evaluated once on the final test.
- Final test was not used for method selection or tuning.
- Selected method final-test MAE: 8.530
- Best simple-baseline final-test MAE: 8.530
- Selected method beats best test baseline (descriptive only, not selection): False

CRITICAL LIMITATIONS
- Source publication/reporting latency is not verified. Do not describe this as an operational real-time forecast yet.
- Adjacent four-week targets overlap in time, so test scores are not independent weekly observations.
- Feature coefficients/importances are descriptive, not causal explanations.
- No canonical yemen_weekly_model_ready.csv was created or overwritten.
- No raw input data, complete model table, or model binary is included in the review package.
