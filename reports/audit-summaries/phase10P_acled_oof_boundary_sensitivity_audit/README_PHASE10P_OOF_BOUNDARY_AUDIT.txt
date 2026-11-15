PHASE 10P — ACLED TRAIN-ONLY OOF BOUNDARY SENSITIVITY AUDIT

Input: $PROJECT_ROOT/reports/phase10O_acled_train_only_baseline_screen/run_20261025_235950/phase10o_train_only_oof_predictions.csv
Primary lag: 2 weeks (hypothetical only).
Primary lag OOF origins: 200; strict no-cross-year subset: 149;
boundary-affected subset: 51.

This audit only reads the Phase 10O train-screen OOF predictions. It compares metrics
for all OOF origins, strict_no_split_window_eligible=True, and boundary-affected origins.
It does not load or score the reserved later 40%, does not fit models, and does not
modify canonical files. Results are descriptive and are not operational forecasts.

Publication/reporting latency remains unverified. The strict subset is a sensitivity
analysis, not a reason by itself to promote a different model.

Validation: 13 PASS; 0 FAIL.
