PHASE 10E — NON-OVERLAPPING TARGET-WINDOW ROBUSTNESS AUDIT

Purpose
Evaluate whether the modest Random Forest advantage seen in Phase 10D holds when predictions are evaluated in four interleaved offsets that each avoid direct overlap of four-week target windows.

Source run
$PROJECT_ROOT/reports/phase10D_rolling_origin_robustness_audit/run_20261025_221933

Scope and safeguards
- Reads only Phase 10D OOF predictions and the Phase 10D manifest.
- Does not fit models.
- Does not read validation-candidate or final-test outcomes.
- Does not create or overwrite canonical model-ready files.

Key results
- Pooled OOF RF MAE: 10.855
- Pooled OOF persistence MAE: 11.125
- RF minus persistence MAE: -0.270 (negative favors RF)
- RF lower MAE in 3/4 non-overlap offsets
- RF lower MAE in 2/5 folds
- Conservative decision label: RF_HAS_SMALL_DESCRIPTIVE_ADVANTAGE_BUT_NOT_PROMOTED

Cautions
- Pooled OOF target windows overlap and metrics are temporally dependent.
- Each offset removes direct four-week target overlap, but broader serial dependence can remain.
- Bootstrap intervals are exploratory, not proof of statistical significance.
- Publication/reporting latency remains unverified. No claim of real-time forecasting is made.

Validation
13 PASS; 0 FAIL.
