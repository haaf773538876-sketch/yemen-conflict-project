PHASE 10Q — ACLED SOURCE/BOUNDARY RECONCILIATION + OOF MECHANISM AUDIT

This read-only audit reconciles Yemen-only rows from the harmonized ACLED weekly source to the 616-row national Saturday-week totals, verifies the 10 explicitly split source-export weeks against the independent boundary audit, then classifies Phase 10O primary-lag OOF origins by whether a split-flagged week touches the target window, feature history, both, or neither.

It reads only the Phase 10O TRAIN-ONLY OOF predictions and only boundary metadata columns from Phase 10N for matching OOF origins. The reserved later 40% target outcomes are not loaded or scored. No models are fitted and no canonical files are changed.

Weekly total rows: 616
Yemen harmonized grouped rows: 32657
Split-flagged weeks: 10
Unflagged Saturday-Friday calendar-crossing week(s): 2014-12-27
Primary-lag OOF origins: 200
Boundary classes: {'neither_target_nor_feature_history_affected': 149, 'feature_history_only_affected': 39, 'target_window_only_affected': 12}
Validation passes: 18
Validation failures: 0

Interpretation guardrails:
- A split-flagged week is not automatically a bad or invalid week; the flag records source-export split aggregation.
- Reconciliation against the national weekly totals supports arithmetic consistency, not completeness or historical publication timing.
- Performance on boundary-affected origins is descriptive only; do not select a model solely from a subset.
- Assumed data lag = 2 weeks remains hypothetical.
