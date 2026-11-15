PHASE 9J — CROSS-SOURCE VALIDATION & REPORTING-REGIME CHANGE AUDIT

Run ID: 20261024_213458

PRIMARY SOURCE
$PROJECT_ROOT/raw_data/yemen_data_project_saudi_airwar_2015_2022_raw.csv

Primary-source SHA256 verified:
True

OVERLAPPING SOURCE WINDOW
2015-03-26 to 2022-03-31

TEMPORAL COMPARISON WINDOWS
Monthly:
2015-04 through 2022-02, complete calendar months only.

Weekly:
Monday-start weeks from 2015-03-30 through 2022-03-21.

AVAILABLE EXTERNAL SOURCES
['ucdp_ged_event_records']

KEY FILES
- phase9j_source_inventory.csv
- phase9j_monthly_cross_source_panel.csv
- phase9j_weekly_cross_source_panel.csv
- phase9j_annual_cross_source_summary.csv
- phase9j_cross_source_correlations.csv
- phase9j_pre_post_comparison.csv
- phase9j_validation_checks.csv

INTERPRETATION LIMITATIONS
1. Source counts are not interchangeable measures of actual conflict intensity.
2. ACLED, UCDP GED, and the Saudi airwar dataset have different event definitions
   and coverage rules.
3. This phase does not perform one-to-one matching of records across sources.
4. Correlations are descriptive, not causal.
5. Linear detrending removes only a fitted linear trend; it does not remove every
   temporal dependency or reporting bias.
6. Annual-file ACLED years not present in the input files remain unavailable,
   rather than being treated as zero-event years.
7. No raw source records were edited or automatically deduplicated.

NEXT DECISION
Review the source inventory and validation checks before interpreting the
cross-source correlations. If the sources move differently, investigate their
event definitions and reporting practices before drawing conclusions about
underlying conflict changes.
