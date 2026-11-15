PHASE 10N — ACLED-NATIVE WEEKLY TARGET DEFINITION AUDIT

Candidate target:
  ACLED_EVENTS_NEXT4_NATIVE_SATURDAY_WEEKS_V1
  Sum of ACLED national weekly event counts in the next 4 source-native Saturday-start weeks.

Source:
  $PROJECT_ROOT/raw_data/acled_weekly/acled_yemen_national_weekly_totals_2015_2026.csv
  SHA-256: af425a33457ffaabd477a984c99c0ca09daff566dfe82c794c0ba264f556f9ef

Coverage:
  2014-12-27 through 2026-10-10 (labels)
  latest bin end: 2026-10-16
  source rows: 616
  calendar weeks: 616
  missing calendar weeks: 0
  event total: 119862.0
  fatalities total: 174368.0

Important:
- This builds candidate target-origin rows only. It does NOT train a model or issue a forecast.
- ACLED remains separate from official UCDP GED, UCDP Candidate, and YDP.
- Saturday-start bins are not relabeled as Monday-start.
- Missing source weeks are not zero-filled.
- Cross-year split flags are reported and a strict no-flag sensitivity eligibility field is provided.
- Assumed publication lags are hypothetical sensitivity scenarios, not measured latency.
- Actual row publication/availability time is still unverified.
- No canonical model-ready file is written or overwritten.

Candidate origin rows by hypothetical lag:
 assumed_data_lag_weeks  target_horizon_weeks  complete_future_target_windows  complete_history_and_target_origins  strict_no_cross_year_split_origins latest_eligible_origin_week_start_saturday  publication_latency_verified                                                                    interpretation
                      0                     4                             612                                  600                                 430                                 2026-09-12                         False hypothetical lag sensitivity only; not evidence of actual historical availability
                      1                     4                             612                                  599                                 429                                 2026-09-12                         False hypothetical lag sensitivity only; not evidence of actual historical availability
                      2                     4                             612                                  598                                 428                                 2026-09-12                         False hypothetical lag sensitivity only; not evidence of actual historical availability
                      4                     4                             612                                  596                                 426                                 2026-09-12                         False hypothetical lag sensitivity only; not evidence of actual historical availability
                      8                     4                             612                                  592                                 422                                 2026-09-12                         False hypothetical lag sensitivity only; not evidence of actual historical availability

Validation:
  PASS: 17
  FAIL: 0

This is an audit/definition phase only. Review the package before model-building.
