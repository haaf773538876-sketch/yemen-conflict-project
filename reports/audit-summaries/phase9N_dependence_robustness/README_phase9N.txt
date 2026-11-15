PHASE 9N — DEPENDENCE-ROBUST FIXED EFFECTS & INFLUENCE DIAGNOSTICS

Input Phase 9M-R run:
$PROJECT_ROOT/reports/phase9M_mapping_reconciliation/run_20261024_234846

Output folder:
$PROJECT_ROOT/reports/phase9N_dependence_robustness/run_20261024_235630

Primary scenario:
WITH_CONFIRMED_CAPITAL_ALIAS

Outputs:
- phase9n_fixed_effects_cluster_sensitivity.csv: week-clustered, governorate-clustered and two-way clustered covariance estimates.
- phase9n_leave_one_governorate_out.csv: influence of omitting each governorate from the two-way-FE coefficient.
- phase9n_leave_one_year_out.csv: influence of omitting each calendar year label. The 2022 support is partial.
- phase9n_panel_summary.csv: panel balance, uniqueness and count checks by scenario.
- phase9n_validation_checks.csv: validation results.
- phase9n_manifest.json: machine-readable run record.

Important limitations:
- These are associational diagnostics, not causal estimates and not one-to-one event matching.
- Week and governorate clustering are sensitivity checks; with a limited number of governorates, cluster-robust inference should be treated cautiously.
- The YDP and ACLED sources have a documented research collaboration; the association is not fully independent external validation.
- '100% coverage' in the primary reconciliation scenario means all Saudi source records inside the common-week window were mapped to matched governorates. It does not imply all ACLED geographies are matched; Suqutra remains a separate ACLED-only geography in this comparison.
- Raw files and prior phase output folders were not modified.
