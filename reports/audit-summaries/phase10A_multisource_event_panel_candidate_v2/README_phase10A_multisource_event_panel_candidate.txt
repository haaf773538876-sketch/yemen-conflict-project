PHASE 10A.1 — MULTI-SOURCE EVENT PANEL COVERAGE FIX

This is an auditable candidate only. It does NOT overwrite or create the canonicalfiles yemen_weekly_event_panel.csv or yemen_weekly_model_ready.csv.

Calendar: Monday-start weeks from 2014-12-29 to 2026-09-28 (614 rows).
YDP source records remain separate from official UCDP GED and from the 2026 candidate extract.
YDP values are missing outside the verified YDP coverage window, not filled with zero; the first and last observed bins are flagged as partial source edges.
GED coverage uses release-wide minimum and maximum dates. Full weeks are zero-filled when no GED event rows exist, the final partial week is flagged, and post-release weeks remain missing.
ACLED is filtered to country == Yemen before weekly aggregation. Its Saturday-native bins are not relabeled as Monday weeks; any separate national weekly reference is used for validation only.
Phase8C, Phase8D, and 2026 candidate counts remain separate. Matching weekly counts are not independent confirmation and must not be added together.

The 612-row model calendar is indicated only by a boolean eligibility flag. No model-ready file is produceduntil target and feature timing definitions are confirmed.

Validation passes: 19
Validation failures: 0
Checks not run: 0
This revision filters ACLED to Yemen only and fixes GED source-coverage zero filling.
Candidate panel: yemen_weekly_event_panel_candidate_DO_NOT_USE_AS_FINAL.csv
