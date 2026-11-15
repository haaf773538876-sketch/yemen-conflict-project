PHASE 10G — ASSUMED REPORTING-LAG SCENARIO SENSITIVITY AUDIT

Purpose: measure how the retrospective forecasting results change when GED history is artificially cut off 0, 1, 2, 4, or 8 weeks before each forecast origin. These are hypothetical delays, not measured source latencies.

Training/evaluation scope: TRAIN_CANDIDATE origins only. Each lag scenario uses an expanding-window TimeSeriesSplit with 5 folds, 40 OOF origins per fold, and a 4-origin gap. Validation and final-test outcomes are not used.

Target: UCDP GED event-record total in the four complete weeks after forecast origin. For lag L, model features and the persistence baseline end at origin t-L while the target remains t+1 through t+4. This models a stale-information scenario.

Source availability remains NOT VERIFIED. A fixed-lag stress test does not establish the true publication or revision lag of a dataset. In particular, historical GED data are from a frozen release, so a record may have been added/revised after its occurrence date.

Panel rows: 614
TRAIN_CANDIDATE labeled origins read: 359
Lag scenarios: 0, 1, 2, 4, 8 weeks
Validation counts: 18 PASS, 0 FAIL

No canonical model-ready file was created or overwritten. This package contains only model diagnostics and training-split OOF predictions, not raw event-level source records.
