# Phase 12B.3 — Source Resource Identity Audit

- Run ID UTC: `20261027T201525Z`
- Input index: `$PROJECT_ROOT/reports/phase12B_2_evidence_registry_integration/run_20261027T201123Z/phase12b2_integrated_evidence_entity_index.csv`

## Results

- Evidence records: 21
- Distinct URL-based resources: 14
- Resources with multiple evidence IDs: 7
- Indicator links matched: 56
- Indicator links unresolved: 0

## Interpretation limits

- Same URL does not prove the page content was unchanged over time.
- Same URL does not prove identical claims or publication versions.
- Same source family does not mean independent corroboration.
- Evidence records were not deleted or merged.
- Claims were not independently fact-checked in this phase.
- Forecasting outputs were not modified.

## Outputs

- `phase12b3_duplicate_resource_review.csv`
- `phase12b3_evidence_resource_links.csv`
- `phase12b3_indicator_link_recheck.csv`
- `phase12b3_manifest.json`
- `phase12b3_source_family_audit.csv`
- `phase12b3_source_resource_registry.csv`
- `phase12b3_unresolved_indicator_links.csv`