PHASE 9G — MULTIPLE-TESTING AND QUALITY-BIAS DECISION GATE
=========================================================

Source:
$PROJECT_ROOT/raw_data/yemen_data_project_saudi_airwar_2015_2022_raw.csv

Source SHA256:
6c77cb1f098ba483f4546e1eebba8ffd3b0ba8ce1f76c7a06b1b8769ef119bf2

Run ID:
20261024_203708

Complete weeks:
365

Estimable quality metrics:
8

Circular-shift procedure:
All circular rotations of each linearly detrended quality series are
evaluated against the linearly detrended source-record volume series.

Multiple testing:
1. Holm family-wise error adjustment on circular-shift p-values.
2. max-T adjustment using the maximum absolute correlation across
   estimable quality metrics under each common circular shift.

Sensitivity analyses:
1. Raw Pearson correlation.
2. Linear detrending.
3. Quadratic detrending.
4. First-difference correlation.
5. Spearman correlation of linearly detrended residuals.
6. Four consecutive chronological windows with separate linear detrending.

Important limitations:
- Circular-shift inference assumes the detrended time series are
  sufficiently shift-invariant for this test to be informative.
- First-difference correlations describe weekly changes and are not
  the same estimand as correlations between levels.
- Temporal-window correlations are exploratory and use shorter samples.
- Correlation does not establish causality.
- Source-record volume is not a verified count of real-world attacks.
- Missingness and Unknown percentages measure recorded-data quality,
  not conflict intensity.
- No records were deleted or merged and no source values were modified.

Output files:
- phase9g_primary_detrended_correlations.csv
- phase9g_detrending_sensitivity.csv
- phase9g_temporal_window_sensitivity.csv
- phase9g_validation_checks.csv
- phase9g_detrended_correlation_summary.png
