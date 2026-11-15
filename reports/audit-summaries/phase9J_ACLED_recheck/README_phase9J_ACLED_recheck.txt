PHASE 9J — TARGETED ACLED RECHECK

Output folder: $PROJECT_ROOT/reports/phase9J_ACLED_recheck/run_20261024_224519
Saudi raw SHA256 verified: True
Saudi raw original dimensions: (25055, 19)
ACLED SHA256: 3ea193ba73c2c2440f5b31cd6efa5ca42073703e09405ff800f267f1bdef7b3d
Aligned Saturday-Friday weeks: 365
Saudi source rows assigned to common complete weeks: 24956
Weeks with zero Saudi source records: 1
Weeks without ACLED aggregate rows: 0

Corrections made:
- Raw source dimensions are checked before helper columns are added.
- Empty Saudi week bins are zero for record counts, instead of NaN.
- Unknown-time percentage is undefined when the denominator is zero.
- Original raw files and the previous Phase 9J run are not overwritten.

Interpretation:
- Cross-source correlations are descriptive and are not causal estimates.
- The two sources have different event definitions and coverage.
- ACLED rows are weekly/geographic/event-category aggregates; rows are not themselves event counts.
