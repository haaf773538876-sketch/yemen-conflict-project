PHASE 9M-R — GOVERNORATE ALIAS RECONCILIATION & COVERAGE SENSITIVITY

Output folder: $PROJECT_ROOT/reports/phase9M_mapping_reconciliation/run_20261024_234846
Comparison support: 365 complete Saturday-Friday weeks,
from 2015-03-28 to 2022-03-19.

Why this rerun exists:
Phase 9M matched 17 governorates but its mapping audit still listed four Saudi labels
as UNMAPPED_REQUIRES_REVIEW: Capital, Dhalie, Maharah, Saada. It also listed ACLED-only
labels including Ad Dali, Al Mahrah, Amanat al Asimah, Sa'dah, and Suqutra. The Phase 9M
manifest's unmatched Saudi canonical list did not agree with the raw-label audit.
This run reports mapping and unmatched labels separately and compares three scenarios.

Scenarios:
1. BASELINE_PHASE9M: exactly the prior explicit alias set.
2. CONFIRMED_SPELLING_ALIASES: additionally maps Dhalie -> Ad Dali,
   Maharah -> Al Mahrah, and Saada -> Sa'dah.
3. WITH_CONFIRMED_CAPITAL_ALIAS: adds Capital -> Amanat al Asimah, based on the user's
   explicit administrative-label clarification. Amanat al Asimah is kept distinct from
   Sana'a Governorate. The spelling-only scenario remains for sensitivity comparison.

Administrative geography decisions:
- Maharah -> Al Mahrah (المهرة).
- Saada -> Sa'dah (صعدة).
- Dhalie -> Ad Dali (الضالع).
- Capital -> Amanat al Asimah (أمانة العاصمة), not Sana'a Governorate.
- Suqutra -> Socotra Island; it remains ACLED-only if no corresponding Saudi source
  geography/records exist. It is never reassigned to a mainland governorate.

Coverage:
Each scenario reports how many Saudi source rows in the 365-week common window are retained
inside matched governorates and how many are excluded due to unresolved/missing geography.
These are SOURCE RECORDS, not verified munition counts.

Key caveats:
- YDP record units and ACLED event units differ.
- ACLED documents a research partnership with YDP, so their association is not fully
  independent external validation.
- ACLED aggregates Air/drone strike events using its own date/location/actor coding rules.
- Two-way fixed-effects results are associational. Standard errors clustered by week alone
  may not resolve all serial correlation; use as diagnostics, not causal estimates.
- 2022 is partial and ends on 2022-03-19.
- Suqutra is Socotra Island, a separate geography. It remains unmatched if no corresponding
  Saudi governorate label/records exist; no zero records are imputed to force a match.
- Capital is mapped to Amanat al Asimah in the full user-confirmed scenario; plain Sana'a
  remains the separate Sana'a Governorate label.

Review first:
- phase9m_reconciliation_alias_review.csv
- phase9m_reconciliation_mapping_audit.csv
- phase9m_reconciliation_unmatched_labels.csv
- phase9m_reconciliation_scenario_summary.csv
- phase9m_reconciliation_geographic_correlations.csv
- phase9m_reconciliation_two_way_fixed_effects.csv
- phase9m_reconciliation_validation_checks.csv

No raw data or previous run folder was modified.
