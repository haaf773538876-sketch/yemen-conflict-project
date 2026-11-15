# Phase 12B.1 — Evidence Coverage Repair Audit

- Run ID UTC: `20261027T194423Z`
- Project root: `$PROJECT_ROOT`
- Phase 12B master: `reports/phase12B_evidence_harmonization/run_20261027T193646Z/phase12b_evidence_entity_index.csv`
- Indicator mapping: `reports/phase12B_evidence_harmonization/run_20261027T193646Z/phase12b_indicator_evidence_link_audit.csv`

## Summary

- Known evidence IDs: 15
- Indicator-map evidence IDs: 13
- IDs requiring coverage search: 6
- Candidate CSV files scanned: 117
- Candidate row hits: 91
- Read errors: 1
- Large files skipped: 0
- Duplicate URL groups in the existing master: 4

## Coverage by ID

| Evidence ID | Primary record candidates | Phase 11F candidates | Reference-only hits | Status |
|---|---:|---:|---:|---|
| EVD-11F-001 | 12 | 3 | 9 | PHASE11F_PRIMARY_RECORD_CANDIDATE_FOUND |
| EVD-11F-002 | 10 | 3 | 4 | PHASE11F_PRIMARY_RECORD_CANDIDATE_FOUND |
| EVD-11F-003 | 9 | 3 | 5 | PHASE11F_PRIMARY_RECORD_CANDIDATE_FOUND |
| EVD-11F-004 | 11 | 3 | 4 | PHASE11F_PRIMARY_RECORD_CANDIDATE_FOUND |
| EVD-11F-005 | 9 | 3 | 4 | PHASE11F_PRIMARY_RECORD_CANDIDATE_FOUND |
| EVD-11F-006 | 11 | 3 | 3 | PHASE11F_PRIMARY_RECORD_CANDIDATE_FOUND |

## Interpretation limits

- A reference to an evidence ID is not the original evidence record.
- A matching row is only a candidate until its schema and provenance are reviewed.
- Duplicate URLs do not automatically imply identical content or identical publication dates.
- No original records were merged or modified.
- No geopolitical claims were verified in this phase.
- No forecasting was performed.

## Output files

- `phase12b1_candidate_evidence_rows.csv`
- `phase12b1_duplicate_url_audit.csv`
- `phase12b1_missing_id_coverage.csv`
- `phase12b1_read_errors.csv`
- `phase12b1_scanned_files.csv`
- `phase12b1_skipped_large_files.csv`