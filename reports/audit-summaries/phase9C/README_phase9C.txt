PHASE 9C — TEMPORAL REPORTING QUALITY AUDIT

Source hash verified:
True

Source rows:
25055

Valid-date rows:
25054

Invalid-date rows:
1

Weekly buckets:
367

Weekly source-record total:
25054

Weekly counts match Phase 8R:
True

This phase measures source-field completeness and explicit Unknown rates
across time. It does not establish why these rates change.

Interpretation:
- Annual 2015 and 2022 totals cover partial years.
- Unknown and blank values are kept separate.
- A change in missingness does not by itself prove a change in
  real-world conflict intensity.
- This is a descriptive data-quality audit, not a production forecast.

All validation checks passed:
False

Records deleted: 0
Source fields modified: 0
Datasets merged: False
Production model saved: False


VALIDATION REPAIR NOTE
----------------------
The original source file was read independently for the column-count check.
Verified original source shape: (25055, 19).
The earlier validation expression incorrectly counted the temporary date
helper column when deciding whether the raw source had 19 columns.

No source data or analytical results were modified.

Source SHA256 verified: True
All validation checks passed after repair: True
