PHASE 10D — ROLLING-ORIGIN ROBUSTNESS AUDIT

PURPOSE
Evaluate whether fixed learned candidates improve on simple baselines through expanding-window folds that use TRAIN_CANDIDATE origins only.

DATA PROTECTION
- VALIDATION_CANDIDATE and FINAL_TEST_CANDIDATE targets are not used in CV fit, scoring, selection, or tuning.
- This script does not read Phase 10C final-test metrics or predictions.
- No canonical model-ready panel is created or overwritten; no trained model is saved.

DESIGN
- Expanding-window time-series folds: 5
- Validation origins per fold: 40
- Embargo gap: 4 forecast origins (four weeks), checked against target-window end.
- Methods: training mean, last-four-week persistence, fixed Ridge, fixed Random Forest.
- Features: GED history ending at or before each origin and calendar features only.

OVERALL POOLED OUT-OF-FOLD RESULTS (TRAIN_CANDIDATE ONLY)
- Lowest-MAE method: random_forest_fixed
- Lowest-MAE pooled OOF MAE: 10.855
- Persistence OOF MAE: 11.125
- Best learned candidate by pooled OOF MAE: random_forest_fixed (10.855)

LIMITATIONS
- Adjacent four-week target windows overlap, so pooled OOF metrics are dependent.
- These are retrospective scores on a frozen source release, not real-time forecasting evidence.
- Publication/reporting latency remains unverified.
- Fixed candidates only; no hyperparameter tuning is performed.

Validation checks: 12 PASS; 0 FAIL.
