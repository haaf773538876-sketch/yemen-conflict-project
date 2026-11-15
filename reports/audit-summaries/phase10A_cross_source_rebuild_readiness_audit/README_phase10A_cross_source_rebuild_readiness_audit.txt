PHASE 10A — CROSS-SOURCE REBUILD-READINESS AUDIT

Project root: $PROJECT_ROOT
Output: $PROJECT_ROOT/reports/phase10A_cross_source_rebuild_readiness_audit/run_20261025_203322

This is a read-only inventory. It does not create or replace the canonical missing weekly panels.
Source event definitions are kept separate: YDP rows, ACLED events, and UCDP GED events are not summed into a single count unless a defined target explicitly requires it.
Do not encode gaps in YDP coverage as zero activity unless supported by source semantics.
Expected event calendar: 614 Monday-start bins (2014-12-29 to 2026-09-28).
Expected model calendar: 612 Monday-start bins (2015-01-05 to 2026-09-21).
