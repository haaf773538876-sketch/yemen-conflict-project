PHASE 9P — UCDP VIOLENCE-TYPE STRATIFICATION & MISSING-GEOGRAPHY AUDIT
Run: 20261025_002238
Input Phase 9O run: $PROJECT_ROOT/reports/phase9O_UCDP_triangulation/run_20261025_001547
Common Saturday-Friday week labels: 2015-03-28 to 2022-03-19 (365 weeks)
UCDP GED ZIP SHA256 verified: True
UCDP GED records in the common window: 3638
Shared governorates: 21
Rows with missing/unmapped admin_1 in the common window: 102

Violence type codes based on the UCDP GED codebook:
1 = state-based conflict; 2 = non-state conflict; 3 = one-sided violence.
Any missing/unexpected codes are retained under UNKNOWN_OR_UNEXPECTED_TYPE, not dropped.

Interpretation limits:
- These are broad-context event/fatality comparisons, not airstrike-specific validation.
- No one-to-one event matching and no causal inference.
- The national series includes all UCDP GED Yemen rows in the common window, including rows with missing admin_1.
- The governorate-week panel is restricted to the 21 governorates shared by the Phase 9O YDP and ACLED panel.
- Missing/unmapped admin_1 events are exported for review; no geography is imputed.
- For weeks with no UCDP events, event count and fatalities are zero; where events exist but all best estimates are missing, fatalities stay missing.
- Original raw data and prior phase outputs were not modified.

Outputs:
- phase9p_ucdp_violence_type_summary.csv
- phase9p_ucdp_type_correlations_national.csv
- phase9p_ucdp_type_correlations_geographic.csv
- phase9p_ucdp_national_type_weekly_panel.csv
- phase9p_ucdp_governorate_type_weekly_panel.csv
- phase9p_ucdp_missing_admin1_records.csv
- phase9p_ucdp_admin1_type_mapping_audit.csv
- phase9p_ucdp_type_coverage_summary.csv
- phase9p_ucdp_type_annual_summary.csv
- phase9p_ucdp_type_validation_checks.csv
- phase9p_ucdp_type_manifest.json
