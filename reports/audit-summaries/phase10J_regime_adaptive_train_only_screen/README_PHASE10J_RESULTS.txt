PHASE 10J — REGIME-ADAPTIVE CANDIDATE SCREEN (TRAIN SPLIT ONLY)

Purpose: test fixed recency-aware models and simple recent-rate baselines in rolling-origin CV
inside TRAIN_CANDIDATE only, following the Phase 10I shift diagnosis.

Training origins: 359
Last training origin: 2021-11-29
Features: 26 historical GED/calendar features
Rolling CV: 5 folds; 40 validation origins per fold; 4-origin embargo.
OOF predictions per method: 200

Best pooled OOF MAE (descriptive, not auto-promoted): blend_last4_and_trailing13_baseline = 10.256
Persistence pooled OOF MAE: 11.125
Best method fold wins vs persistence: 5/5

No validation or final-test target outcomes were used. The panel was truncated at the last
training origin before features were generated. The model screen is exploratory and should not
be interpreted as proof of real-time forecasting. Publication/reporting latency remains unverified.
No canonical model-ready files were created or overwritten.

Review the model summary, fold metrics, fold boundaries, OOF predictions, and validation checks.
Do not tune against the previously inspected final holdout; treat that holdout as consumed for
further iterative model-selection decisions.
