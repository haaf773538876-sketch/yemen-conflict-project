PHASE 10H — LOCKED RETROSPECTIVE CHALLENGER HOLDOUT COMPARISON

Purpose: one-time comparison of a fixed Phase 10D/10G Random Forest challenger against the persistence baseline on the existing FINAL_TEST_CANDIDATE split.

IMPORTANT CAVEATS
- Phase 10C already reported persistence scores on this split. This is a secondary locked challenger assessment, NOT a pristine blind test.
- The forest configuration was pre-specified from train-only rolling-origin experiments. No hyperparameter search or test-based tuning was performed in this run.
- Do not tune models based on this result or repeatedly reuse this holdout.
- Publication/reporting latency is NOT VERIFIED. This is retrospective evaluation against a frozen GED release, not operational real-time validation.
- No canonical model-ready file was created/overwritten; no model binary was saved.

Holdout rows: 100
Training rows for fit: 359
Validation rows included in final fit: 100
Features: 26
Validation checks: 16 PASS, 0 FAIL

Final retrospective metrics
- Persistence MAE: 8.530000
- Fixed RF MAE: 10.050100
- RF minus persistence MAE: 1.520100 (negative favors RF)
- RF MAE improvement vs persistence: -17.821%
- Paired moving-block bootstrap 95% interval for RF-minus-persistence absolute-error difference: [-0.992778, 4.113541]

Interpretation: the holdout comparison is descriptive. The interval is an approximate dependence-aware summary, not proof of statistical superiority or real-time availability.
