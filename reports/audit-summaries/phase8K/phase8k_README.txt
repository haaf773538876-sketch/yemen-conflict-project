PHASE 8K — DATA QUALITY & MODEL READINESS AUDIT

Inputs:
- Original UCDP Candidate source
- Phase 8H frozen baseline
- Phase 8J event-level analytical copy
- Phase 8J weekly analytical panel

Integrity:
- Raw source SHA256: 134da9b3df08b65266802c4b662e572f396c70c92ab62297319be657540bcede
- Phase 8H baseline SHA256: 134da9b3df08b65266802c4b662e572f396c70c92ab62297319be657540bcede
- Hash matches: True
- Source Yemen 2026 rows: 576
- Phase 8J rows: 576
- ID sets match: True

Dates:
- Earliest parsed event date: 2026-01-01
- Latest parsed event date: 2026-09-30
- Missing/unparseable dates: 0

Weekly reconciliation:
- Weekly buckets: 40
- Weekly total candidate records: 576
- Dated events: 576
- Totals reconcile: True

Interpretation notes:
- Candidate record counts are not automatically confirmed counts of violence.
- Weeks at the start/end of a selected time window may be partial.
- Missing values are reported and are not automatically imputed.
- Casualty fields are profiled separately, not merged into one total.
- No records were deleted or merged.
- No predictive model was trained in this phase.

Phase 8K is a diagnostic gate, not a forecasting result.