# Phase 12B.2 — Evidence Registry Integration

- Run ID UTC: `20261027T201123Z`
- Previous index: `reports/phase12B_evidence_harmonization/run_20261027T193646Z/phase12b_evidence_entity_index.csv`
- Phase 11F timeline: `reports/phase11F_source_diversity_and_capture_audit/run_20261026_204026/phase11f_expanded_evidence_timeline.csv`

## Results

- Previous master records: 15
- New Phase 11F records added: 6
- Integrated master records: 21
- Indicator-map rows: 56
- Matched indicator rows: 56
- Unresolved indicator rows: 0
- Possible duplicate URL groups: 7

## Important limits

- This phase integrates records; it does not verify their claims.
- HTTP success is not proof that the source's claim is true.
- A date-only publication record is not an exact publication timestamp.
- Post-forecast-origin material remains ineligible for the locked forecast.
- Duplicate URLs are flagged for review, not automatically merged.
- Original files and previous forecast outputs were not modified.

## Outputs

- `phase12b2_duplicate_url_audit.csv`
- `phase12b2_existing_id_review.csv`
- `phase12b2_indicator_link_recheck.csv`
- `phase12b2_indicator_links_still_unresolved.csv`
- `phase12b2_integrated_evidence_entity_index.csv`
- `phase12b2_phase11f_consistency.csv`
- `phase12b2_phase11f_duplicate_ids.csv`
- `phase12b2_phase11f_imported_records.csv`
- `phase12b2_relationship_link_recheck.csv`
- `phase12b2_run_manifest.json`