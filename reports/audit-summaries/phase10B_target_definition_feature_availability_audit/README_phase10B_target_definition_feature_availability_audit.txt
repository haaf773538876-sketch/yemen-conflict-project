PHASE 10B — TARGET DEFINITION + FEATURE AVAILABILITY AUDIT

PURPOSE
This is an audit-only phase. It does not train a model and does not create or overwrite
canonical model files.

INPUT
Phase 10A.1 candidate panel: $PROJECT_ROOT/reports/phase10A_multisource_event_panel_candidate_v2/run_20261025_213243/yemen_weekly_event_panel_candidate_DO_NOT_USE_AS_FINAL.csv
Panel SHA-256: 4ab3d4ed85178db68957ffa69a191ebbb918307d814543554dbdb27ddf7dac68
Panel rows: 614; model-calendar reference rows: 612

PRIMARY TARGET CANDIDATE
For forecast origin week t, assumed to be AFTER the weekly aggregate for t is observed,
the continuous outcome is the number of official frozen-release UCDP GED event records in
the next four fully covered Monday-start weeks t+1 through t+4. All four target weeks and
the trailing four-week baseline through t must be fully covered. Unknown/out-of-coverage
weeks are not zero-filled.

WHY START WITH A CONTINUOUS TARGET?
It avoids prematurely imposing an arbitrary political/military definition of "escalation".
Binary escalation thresholds are reported only as sensitivity analyses. Event-record counts
are not equivalent to fatalities, airstrikes, or causal evidence of a political decision.

PUBLICATION-LATENCY CAVEAT
The panel contains event-week labels, but the source publication/ingestion dates were not
verified. This is not enough by itself to claim that every historical predictor was available
in real time on its event date. For a defensible operational forecast, feature availability
and reporting delays must be audited or model claims must be restricted accordingly.

SOURCE HANDLING
- UCDP GED: primary historical target candidate and lagged-history candidates.
- YDP: separate secondary airwar/source-record task; not interchangeable with GED.
- ACLED: source-native Saturday-week series remains unmerged until a defensible alignment/lag rule is documented.
- 2026 UCDP candidate extracts and Phase 8C/8D audits: excluded from the official primary training target.

PROPOSED TEMPORAL SPLIT (NOT FINAL)
- EMBARGO_AT_TRAIN_VALIDATION_BOUNDARY: 4 origins (2021-12-06 to 2021-12-27)
- EMBARGO_AT_VALIDATION_TEST_BOUNDARY: 4 origins (2023-12-04 to 2023-12-25)
- FINAL_TEST_CANDIDATE: 100 origins (2024-01-01 to 2025-11-24)
- TRAIN_CANDIDATE: 359 origins (2015-01-19 to 2021-11-29)
- VALIDATION_CANDIDATE: 100 origins (2022-01-03 to 2023-11-27)
A four-week embargo is proposed at the train/validation and validation/test boundaries so
four-week target windows do not overlap across splits. Final splits should be confirmed after
reviewing the target distribution. The final test block must not be used for model tuning.

VALIDATION
PASS: 11
FAIL: 0

OUTPUTS
- phase10b_target_definition_candidates.csv
- phase10b_target_origin_rows_DO_NOT_USE_AS_TRAINING.csv
- phase10b_feature_availability_audit.csv
- phase10b_temporal_split_proposal.csv
- phase10b_source_role_decisions.csv
- phase10b_validation_checks.csv
- phase10b_target_definition_manifest.json

No model is trained and no canonical model-ready file is created.
