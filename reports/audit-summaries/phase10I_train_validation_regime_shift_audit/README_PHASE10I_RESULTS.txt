PHASE 10I — TRAIN/VALIDATION-ONLY REGIME AND FEATURE SHIFT AUDIT

Scope: TRAIN_CANDIDATE (359) + VALIDATION_CANDIDATE (100) only.
No models were fit. No hyperparameters were tuned. The FINAL_TEST_CANDIDATE split was not scored or summarized.
Publication/reporting latency remains unverified, so the work remains retrospective.

Validation: 10 PASS; 0 FAIL.
Feature rows audited: 26.

Interpretation:
- Compare target summaries and target-by-year rows for changes in the outcome distribution.
- Review feature shift with means, missingness, standardized mean differences, and KS distances.
- Associations are descriptive only, not causal proof, and were not used for automatic feature selection.
- Do not use the phase10H holdout results to tune or choose a new model. Keep the holdout frozen.
- These outputs do not prove real-time availability because publication/reporting latency is still unverified.
