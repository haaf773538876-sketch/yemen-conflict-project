PHASE 8T — MACHINE LEARNING CHALLENGER BACKTEST

Primary target:
Weekly source-record count, not independently verified actual air raids.

Time index:
367 consecutive weeks.

Training split:
293 weeks.

Test window:
2020-11-02 through 2022-03-28.

Evaluation:
One-week-ahead rolling forecasts. Each forecast uses prior observations
only. Models are refit as historical data becomes available.

Methods:
- Previous-week baseline
- Four-week mean baseline
- Thirteen-week mean baseline
- 52-week seasonal-naive baseline
- Ridge Regression
- Poisson Regression
- Random Forest
- HistGradientBoosting

Max Air Raids:
Coverage is audited separately. No ML model was trained on this field
in this phase because weekly sums may omit records with missing values.

Fatalities and civilian casualties:
No ML models were trained on these targets in this phase.

This report is a historical backtest, not a live forecast for Yemen in 2026.