PHASE 9F — VOLUME-QUALITY ROBUSTNESS AUDIT
==========================================

Project root:
$PROJECT_ROOT

Source file:
$PROJECT_ROOT/raw_data/yemen_data_project_saudi_airwar_2015_2022_raw.csv

Source SHA256:
6c77cb1f098ba483f4546e1eebba8ffd3b0ba8ce1f76c7a06b1b8769ef119bf2

Source date range:
2015-03-26 to 2022-03-31

Raw source rows:
25055

Valid-date rows:
25054

Weekly panel rows:
367

Weekly records:
25054

Complete weekly buckets:
365

Monthly panel rows:
85

Complete calendar months:
83


OUTPUT FILES
------------

phase9f_weekly_block_bootstrap_results.csv
    Weekly source-volume/quality correlations.
    Includes raw and linearly detrended correlation estimates,
    block bootstrap results, confidence intervals, and status fields.

phase9f_monthly_quality_panel.csv
    Monthly record counts and quality indicators.
    The first and last source months are marked as boundary months.

phase9f_monthly_volume_quality_sensitivity.csv
    Correlations between monthly volume and quality indicators,
    with and without linear detrending, for:
        1. All months
        2. Complete calendar months only

phase9f_validation_checks.csv
    Data integrity, reconciliation, structural, and output checks.

phase9f_weekly_source_volume.png
    Weekly source record count chart.

phase9f_monthly_target_unknown_pct.png
    Monthly target-Unknown percentage chart.


METHOD
------

The primary weekly analysis excludes the first and last weekly buckets.
The first and last calendar months are excluded from the complete-month
sensitivity analysis.

A linear time trend is removed from both series before the primary
moving-block bootstrap.

Bootstrap block lengths:
[4, 8]

Requested bootstrap replicates per estimable result:
2000

Random seed:
42


INTERPRETATION LIMITATIONS
--------------------------

1. Source-record volume is not a verified count of real-world attacks.
2. Missingness and Unknown percentages describe recorded data quality;
   they are not direct measurements of conflict intensity.
3. A constant quality indicator has an undefined Pearson correlation.
   It is retained and marked as not estimable rather than assigned
   an artificial correlation or confidence interval.
4. Bootstrap confidence intervals are conditional on the detrending
   method and chosen block length.
5. Correlation does not establish causality.
6. A complete calendar bucket means it is not at a source date boundary.
   It does not guarantee complete reporting coverage for every day.
7. No raw source values are changed by this phase.

Run ID:
20261024_200053
