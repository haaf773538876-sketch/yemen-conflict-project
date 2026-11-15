PHASE 9R-C — CORRECTED FEATURE-ID SPATIAL VALIDATION

Input Phase 9R run: $PROJECT_ROOT/reports/phase9R_UCDP_spatial_candidate_audit/run_20261025_004523
Known-ADM1 records: 3536
Missing-ADM1 targets: 102

Corrected known-ADM1 status counts:
 corrected_spatial_comparison  event_records
          MATCH_BY_FEATURE_ID           3525
MISMATCH_BY_FEATURE_ID_REVIEW              2
  NO_POLYGON_CANDIDATE_REVIEW              9

Missing-ADM1 candidate counts:
 where_prec                 spatial_match_status                     assignment_decision                                                                             assignment_reason  event_records
          5 NO_POLYGON_CANDIDATE_KEEP_UNASSIGNED KEEP_UNASSIGNED_NO_AUTOMATIC_ASSIGNMENT        Coarse regional/border/location description; a single polygon hit is only a candidate.              2
          5    ONE_POLYGON_CANDIDATE_REVIEW_ONLY KEEP_UNASSIGNED_NO_AUTOMATIC_ASSIGNMENT        Coarse regional/border/location description; a single polygon hit is only a candidate.             63
          6    ONE_POLYGON_CANDIDATE_REVIEW_ONLY KEEP_UNASSIGNED_NO_AUTOMATIC_ASSIGNMENT Generalized country-wide reference point; a polygon hit is not event-level location evidence.             27
          7 NO_POLYGON_CANDIDATE_KEEP_UNASSIGNED KEEP_UNASSIGNED_NO_AUTOMATIC_ASSIGNMENT Offshore/sea or non-land location context; do not assign a governorate from point-in-polygon.             10

INTERPRETATION
The prior Phase 9R canonical-text comparison produced an inflated mismatch count because several source labels contain diacritics or spelling variants (e.g. Şa‘dah/Sa'dah, Ḩajjah/Hajjah, Aden/‘Adan, Hudaydah/Al Hudaydah, Dali/Ad Dali'). It also collapsed two distinct Sana'a-related boundary features into the same canonical name. This audit instead compares the existing candidate boundary feature indices with an explicit raw ADM1 label -> feature index crosswalk.

This is a correction of the validation comparison, not a new spatial intersection. The point-in-polygon indices are reused from Phase 9R. Only two known-ADM1 events are expected to remain mismatches after applying this explicit crosswalk; those cases should be reviewed individually. Events with no candidate polygon remain unverified.

Crucially, the 102 missing-ADM1 events are NOT assigned to any governorate. They have where_prec codes 5, 6, or 7, and many candidates arise from coarse region/border references, a generalized country-wide point, or offshore/sea references. A unique polygon hit is only a candidate and is not evidence sufficient for automatic assignment.

The raw GED, Phase 9P/9Q panels, and Phase 9R files are read-only. The boundary source represents 2017 and has source/license metadata recorded in the Phase 9R manifest.

Files include corrected status tables, explicit crosswalk, separate mismatch review, missing-ADM1 keep-unassigned audit, validation checks, and manifest.
