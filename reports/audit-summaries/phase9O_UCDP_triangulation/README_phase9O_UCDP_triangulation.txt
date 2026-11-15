PHASE 9O — UCDP GED THIRD-SOURCE CONTEXT TRIANGULATION

Run ID: 20261025_001547
Output directory: $PROJECT_ROOT/reports/phase9O_UCDP_triangulation/run_20261025_001547
Comparison window (Saturday-Friday week labels): 2015-03-28 to 2022-03-19
Complete weeks: 365

Purpose:
- Add UCDP GED as a separately produced, broader conflict-event context source.
- Compare weekly YDP Saudi-airwar records and ACLED Air/drone strike aggregates with UCDP GED event counts and best-estimate fatalities.
- Compare matched governorate-week variation only where at least one mapped UCDP record was observed in the common window.

Important limitations:
- UCDP GED event records are not airstrike-specific and do not match YDP or ACLED event units one-to-one.
- The absence of a row within a mapped governorate-week is treated as zero UCDP records in that cell; a geography with no mapped UCDP records anywhere in the window is excluded from geographic support and reported through the mapping audit.
- UCDP 'best' fatalities are summed only from available numeric values; missing values are retained and reported, not automatically changed to zero for weeks containing events.
- ACLED/YDP has a documented research collaboration, so their association is not fully independent external validation.
- National-level and governorate-week correlations are descriptive, not causal estimates.
- Week labels follow Saturday-Friday bins. UCDP multi-day events are assigned to the week of date_start; they are not expanded across all days/weeks in their date range.
- 2022 coverage is partial and ends with the complete week starting 2022-03-19.
- Original raw files and prior phase outputs are not modified.

Files:
- phase9o_ucdp_national_weekly_panel.csv
- phase9o_ucdp_governorate_weekly_panel.csv
- phase9o_ucdp_correlation_summary.csv
- phase9o_ucdp_geography_mapping_audit.csv
- phase9o_ucdp_admin1_label_diagnostic.csv
- phase9o_ucdp_coverage_summary.csv
- phase9o_ucdp_annual_summary.csv
- phase9o_ucdp_source_inventory.csv
- phase9o_ucdp_validation_checks.csv
- phase9o_ucdp_manifest.json
