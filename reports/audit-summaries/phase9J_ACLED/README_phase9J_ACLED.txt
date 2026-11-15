PHASE 9J — ALIGNED ACLED VALIDATION

ACLED file:
$PROJECT_ROOT/raw_data/acled_weekly/acled_2015_2026_harmonized_all_geographies.csv

Saudi raw SHA256 verified:
True

ACLED SHA256:
3ea193ba73c2c2440f5b31cd6efa5ca42073703e09405ff800f267f1bdef7b3d

Number of complete Saturday-Friday comparison weeks: 365

ACLED metric:
The column acled_reported_events is the sum of the ACLED events field,
not a count of aggregation rows.

Interpretation:
- ACLED and Saudi airwar records have different event definitions.
- Correlations are descriptive, not causal.
- A week with no ACLED aggregation rows was treated as zero recorded events;
  the count is retained in the output to flag this assumption.
- The analysis does not identify one-to-one matching events.
- No original data files were modified or automatically deduplicated.
