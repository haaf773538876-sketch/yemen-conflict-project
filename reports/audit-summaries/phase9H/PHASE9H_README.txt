PHASE 9H — TIME-OF-DAY MISSINGNESS AND REPORTING-REGIME AUDIT
============================================================

Source:
$PROJECT_ROOT/raw_data/yemen_data_project_saudi_airwar_2015_2022_raw.csv

Source SHA256:
6c77cb1f098ba483f4546e1eebba8ffd3b0ba8ce1f76c7a06b1b8769ef119bf2

Source rows:
25055

Valid-date rows:
25054

Invalid-date rows:
1

Date range:
2015-03-26 to 2022-03-31

Weekly records:
25054

Run ID:
20261024_205249


TIME-OF-DAY CLASSIFICATION
--------------------------

blank:
    Empty or whitespace-only raw values.

unknown:
    Literal 'Unknown', case-insensitive after trimming whitespace.

recorded_value:
    Any other nonblank raw value.

The raw source strings are not rewritten. The exact raw-label inventory
preserves original values, including capitalization and whitespace variants.


OUTPUT FILES
------------

phase9h_time_of_day_status_by_year.csv
    Annual status rates with calendar-year coverage metadata.

phase9h_time_of_day_status_by_quarter.csv
    Quarterly status rates and partial-quarter flags.

phase9h_monthly_quality_panel.csv
    Monthly status rates and selected quality indicators.

phase9h_time_of_day_raw_label_inventory.csv
    Exact raw label inventory overall and by year. Whitespace is made
    visible in the JSON representation.

phase9h_time_of_day_by_main_category.csv
    Blank, Unknown, and recorded-value rates by exact raw main-category label.

phase9h_time_of_day_by_governorate.csv
    Blank, Unknown, and recorded-value rates by exact raw governorate label.

phase9h_time_of_day_quality_associations.csv
    Exploratory raw and linearly detrended weekly correlations with
    source record volume and selected quality indicators.

phase9h_validation_checks.csv
    Source integrity, temporal reconciliation, status-count, and file checks.


INTERPRETATION LIMITATIONS
--------------------------

1. This phase is descriptive and exploratory.
2. A temporal co-movement does not prove a change in reporting policy.
3. Source-record counts are not verified counts of real-world attacks.
4. Unknown is kept distinct from blank.
5. Raw label variants are not merged.
6. The original source data is never modified.
7. Correlations are not causal estimates.
8. Status percentages are compositional and sum to 100 percent.
9. Calendar-complete periods are defined by source date boundaries; this
   does not guarantee complete reporting coverage within the period.
