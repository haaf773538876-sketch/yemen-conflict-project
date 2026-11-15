PHASE 8L — HISTORICAL DATA SOURCE COMPATIBILITY AUDIT

Purpose:
Inventory available conflict datasets and inspect their time coverage,
schemas, Yemen coverage and casualty-field consistency.

Output directory:
$PROJECT_ROOT/reports/phase8L/run_20261104_181244

Source files are read-only. No datasets were merged or rewritten.

IMPORTANT:
- Candidate record counts are not automatically confirmed measures of violence.
- Historical sources may use different definitions, coding rules or update
  schedules; inspect compatibility before combining them.
- Casualty sums across records are not a validated total of real-world deaths.
- The source inventory is diagnostic, not a forecasting result.
- No events were deleted or merged.
- No model was trained.

Primary outputs:
- phase8l_source_inventory.csv
- phase8l_source_schema_inventory.csv
- phase8l_year_coverage.csv
- phase8l_casualty_consistency_summary.csv
- phase8l_casualty_row_mismatches.csv
- phase8l_modeling_decision_gate.csv