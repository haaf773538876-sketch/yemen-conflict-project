# Phase 11N — Prospective Evaluation Protocol Lock

- Forecast ID: `ACLED_SHADOW_2026-10-31_2026-11-27_LAG2`
- Forecast origin: 2026-10-24
- Target window: 2026-10-31 through 2026-11-27
- Protocol created (Asia/Aden): 2026-10-27T00:28:31+03:00
- Registration status: **PRE_REGISTERED_BEFORE_TARGET_START**
- Target weekly labels (Saturday-start): 2026-10-31, 2026-11-07, 2026-11-14, 2026-11-21
- Models fit: no
- New forecast created: no
- Target-window outcomes read/scored: no
- Phase 10S altered: no

## Locked comparisons
1. Blend: 1954.308 events.
2. Last-four-week persistence: 2368 events.
3. Trailing-13-week equivalent: 1540.615 events.

## Scoring rule
After the target window has ended and an ACLED source snapshot with complete coverage is obtained, report the actual four-week event total and, for each locked comparison, signed error (`prediction - actual`), absolute error, and absolute percentage error if actual is greater than zero. Keep fatalities separate because no fatality forecast was locked.

## Scenario bands
Use the fixed Phase 11M bands, without probabilities:
- 0–1396: return to or below the previous four-week level.
- 1397–2367: partial easing, but above the previous four-week level.
- 2368–2723: elevated plateau.
- 2724+: further increase, defined mechanically as at least 15% above the 2368-event reference.

## Data-vintage and coverage controls
- Require exactly one source-native Saturday-start row for each target week start: 2026-10-31, 2026-11-07, 2026-11-14, 2026-11-21.
- Do not fill missing target weeks with zero.
- Save and hash the exact evaluation vintage. If later revisions change target-period values, preserve the first evaluated vintage and the revised one separately.
- Record retrieval timestamp and any source publication/release information, while noting that historical publication/reporting latency has not been verified.

## Limitations
The target is ACLED-reported event records, not a direct measure of political/military escalation probability. The assumed two-week lag remains hypothetical. One prospective evaluation cannot establish general predictive skill.
