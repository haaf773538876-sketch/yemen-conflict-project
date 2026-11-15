PHASE 11C — CONTEXT EVIDENCE SOURCE-READINESS AUDIT

Purpose:
- Prepare the project's evidence-ledger structure for contextual news, official statements, and research reports.
- Inventory local filenames and (for CSV/TSV only) inspect a small header/sample to find article-like schemas.
- Carry forward Phase 11B coverage metadata without treating date-span overlap as corroboration.

Pinned Phase 11B run: $PROJECT_ROOT/reports/phase11B_latest_window_corroboration_audit/run_20261026_194731
ACLED latest window (from Phase 11B): 2026-09-19 through 2026-10-16
Local candidate files discovered by filename/schema clues: 1
Likely article-like tabular schemas: 0
Candidate tabular files with both URL and publication-date columns: 0
Independent non-ACLED sources whose date-span is marked as covering the full window: 0

IMPORTANT LIMITS:
1. This script does not connect to the web or download news.
2. File names, timestamps, URLs, and headers do not establish source accuracy, source independence, publication time, or event truth.
3. ACLED national and harmonized files are the same data family, not independent corroboration.
4. UCDP Candidate overlaps only part of the Phase 11B latest four-week window by date span; UCDP GED and YDP historical files do not cover that whole window.
5. Event dates, publication dates and local retrieval times must be recorded separately.
6. Claims about intent, causation or political meaning must be attributed and distinguished from verified event facts.
7. No model was fitted, no forecast was created or changed, and no canonical source file was modified.

Outputs:
- phase11c_prior_source_coverage_summary.csv
- phase11c_phase11b_window_metrics_reference.csv
- phase11c_local_context_file_inventory.csv
- phase11c_contextual_evidence_ledger_template.csv
- phase11c_validation_checks.csv
- phase11c_manifest.json
