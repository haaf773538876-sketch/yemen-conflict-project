PHASE 9Q — UCDP MISSING-ADM1 COORDINATE AND SUPPORT AUDIT

Input Phase 9P run: $PROJECT_ROOT/reports/phase9P_UCDP_violence_type_diagnostics/run_20261025_002238
GED ZIP SHA-256: 8c941d84954e555ee2e54f40fa04d9203bf1e2f962203d0a9930966c4947c667
GED member: GEDEvent_v26_1.csv

This phase re-extracts the 102 Phase 9P events whose ADM1 field was missing and adds available GED location,
coordinate, geo-precision, source, actor, and fatality fields. It separately identifies Socotra/Suqutra events in the common
window because that geography is outside the 21-geography shared support panel.

Coordinate status counts: {'VALID_LAT_LON_PAIR': 102}
Valid coordinate pairs in the broad Yemen bounding box (diagnostic only): 102
Socotra events in common window: 1
Phase 9P national events: 3638
Phase 9P events represented in the 21-geography panel: 3535

IMPORTANT
- This phase does not assign a governorate to any missing-ADM1 event.
- A valid coordinate pair is not by itself proof of correct governorate assignment.
- Do not infer precise governorate location from source IDs, date, fatalities, or event type.
- Next potential step: compare valid coordinates against a verified governorate polygon layer, inspect boundary/version compatibility,
  and preserve a separate uncertain/unassigned category when coordinates/precision are insufficient.
- Raw source files are read-only.

Files:
- phase9q_missing_admin1_enriched.csv
- phase9q_missing_admin1_coordinate_summary.csv
- phase9q_high_priority_missing_location_review.csv
- phase9q_socotra_support_audit.csv
- phase9q_spatial_coverage_reconciliation.csv
- phase9q_validation_checks.csv
- phase9q_manifest.json
