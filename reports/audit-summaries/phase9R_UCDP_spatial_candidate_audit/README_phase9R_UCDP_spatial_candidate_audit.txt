PHASE 9R — UCDP GED MISSING-ADM1 SPATIAL CANDIDATE AUDIT

Inputs:
- Phase 9P run: $PROJECT_ROOT/reports/phase9P_UCDP_violence_type_diagnostics/run_20261025_002238
- Phase 9Q run: $PROJECT_ROOT/reports/phase9Q_UCDP_missing_geography_audit/run_20261025_003155
- Frozen GED SHA-256: 8c941d84954e555ee2e54f40fa04d9203bf1e2f962203d0a9930966c4947c667

Boundary source:
- geoBoundaries Yemen ADM1, pinned release commit 9469f09
- Boundary year represented: 2017
- Source: OpenStreetMap, Wambacher
- License metadata: Open Data Commons Open Database License (ODbL) 1.0; verify license text before redistribution
- Metadata URL: https://www.geoboundaries.org/api/current/gbOpen/YEM/ADM1/
- Pinned GeoJSON URL: https://github.com/wmgeolab/geoBoundaries/raw/9469f09/releaseData/gbOpen/YEM/ADM1/geoBoundaries-YEM-ADM1.geojson
- GeoJSON SHA-256: c8f37864007dd5a75dcd069d7b54823db7876dd42ad217bf48420f05304944b5
- ADM1 polygon count: 22

Results:
- GED common-window events: 3638
- Phase 9Q missing-ADM1 target events: 102
- Target polygon candidate counts: {'ONE_POLYGON_CANDIDATE_REVIEW_ONLY': 90, 'NO_POLYGON_CANDIDATE_KEEP_UNASSIGNED': 12}
- Target review priority counts: {'UNIQUE_POLYGON_LOW_SPATIAL_PRECISION_DO_NOT_AUTO_ASSIGN': 90, 'REVIEW_REQUIRED_NO_UNIQUE_POLYGON': 12}
- Existing ADM1 vs polygon comparison: {'MATCH': 1846, 'MISMATCH_REVIEW': 1465, 'NOT_COMPARABLE_DUPLICATE_BOUNDARY_NAME': 216, 'NOT_COMPARABLE_NO_UNIQUE_POLYGON': 9}

IMPORTANT INTERPRETATION
This phase only emits spatial candidates. It does NOT fill the GED adm_1 field, does NOT rewrite Phase 9P panels, and does NOT treat point-in-polygon as proof of the correct administrative assignment. Duplicate canonical boundary labels are preserved and explicitly flagged rather than silently merged. Review candidate results alongside GED where_prec and the known-ADM1 validation results before making any controlled correction. If candidates remain uncertain, keep the events in an unassigned-ADM1 category.

The downloaded 2017 geoBoundaries layer is sourced from OpenStreetMap/Wambacher and carries ODbL 1.0 license metadata. Preserve attribution and verify terms before redistributing the boundary file.

Files:
- phase9r_missing_adm1_spatial_candidates.csv
- phase9r_all_common_window_spatial_crosswalk.csv
- phase9r_known_adm1_boundary_validation.csv
- phase9r_known_adm1_spatial_mismatches.csv
- phase9r_known_adm1_validation_summary.csv
- phase9r_geo_precision_validation_summary.csv
- phase9r_boundary_source_metadata.json
- phase9r_boundary_feature_name_audit.csv
- phase9r_boundary_duplicate_name_groups.csv
- phase9r_validation_checks.csv
- phase9r_manifest.json
- geoBoundaries-YEM-ADM1.geojson
