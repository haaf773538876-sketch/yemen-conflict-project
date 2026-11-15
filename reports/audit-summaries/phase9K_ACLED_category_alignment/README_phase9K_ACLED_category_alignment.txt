PHASE 9K — ACLED EVENT-TYPE ALIGNMENT

Output folder: $PROJECT_ROOT/reports/phase9K_ACLED_category_alignment/run_20261024_225800
Saudi raw SHA256 verified: True
Saudi original dimensions: (25055, 19)
ACLED SHA256: 3ea193ba73c2c2440f5b31cd6efa5ca42073703e09405ff800f267f1bdef7b3d
Aligned Saturday-Friday weeks: 365
Comparison window: 2015-03-28 to 2022-03-19
Saudi source rows in complete weeks: 24956
Saudi zero-record weeks: 1
ACLED Yemen rows: 32657

Category definitions:
- All ACLED reported events: every Yemen category in the harmonized input.
- Three major political-violence event types: Battles, Explosions/Remote violence,
  and Violence against civilians (defined by event_type).
- Explosions/Remote violence: event_type exact match.
- Air/drone strikes: sub_event_type exact match.
- Battles: event_type exact match.

Interpretation:
- These are weekly, geographic, event-category aggregates; they are not one-to-one matched events.
- Saudi source records and ACLED event totals use different definitions and coverage.
- Raw and detrended correlations are descriptive, not causal estimates.
- 2022 covers only the available complete weeks through 2022-03-19 in this common window.
- Original raw data and prior run folders are not overwritten.
