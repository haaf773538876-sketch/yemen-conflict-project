PHASE 10K — TRAIN-ONLY OOF BLEND ROBUSTNESS AUDIT

Purpose: assess stability of the Phase 10J simple blend against the last-4 persistence baseline.
Source Phase 10J: $PROJECT_ROOT/reports/phase10J_regime_adaptive_train_only_screen/run_20261025_232938
OOF origins per method: {'blend_last4_and_trailing13_baseline': 200, 'last4_persistence_baseline': 200}
Blend pooled OOF MAE: 10.255577
Persistence pooled OOF MAE: 11.125000
Blend MAE improvement vs persistence: 7.815%
Blend fold wins vs persistence: 5/5
Non-overlap offsets: 4
Block bootstrap block lengths: 4 and 8
Validation checks: 13 PASS / 0 FAIL

No models are fit. Only Phase 10J training-split out-of-fold predictions are read.
No validation or final-test outcomes are read. No canonical files are created/overwritten.
The prior final holdout was inspected in Phase 10H and must be treated as consumed for
additional iterative model selection. Therefore this is exploratory robustness analysis,
not a new independent final evaluation. Publication/reporting latency remains unverified.
