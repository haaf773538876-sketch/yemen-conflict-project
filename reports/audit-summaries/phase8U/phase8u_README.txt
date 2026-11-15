PHASE 8U — MULTI-PERIOD FORECAST ROBUSTNESS TEST

Target:
Weekly count of rows in the Saudi airwar source dataset.

Historical input:
$PROJECT_ROOT/reports/phase8R/run_20261024_133710/phase8r_weekly_temporal_panel.csv

Number of observations:
367

Initial historical portion:
60 percent.

Test periods:
Four chronological, non-overlapping blocks.

Evaluation:
Expanding-window, one-week-ahead forecasts.
Each forecast uses historical observations only.

Methods:
- Previous week
- Mean of previous 4 weeks
- Mean of previous 13 weeks
- Seasonal naive at 52 weeks
- Ridge Regression
- Poisson Regression
- Random Forest
- HistGradientBoosting

This is a historical robustness audit, not a live forecast.
Recorded source rows do not necessarily equal actual air raids.
No production model was saved.
No datasets were merged.
No records were deleted.