PHASE 10A — SOURCE-LINEAGE FORENSIC AUDIT
Run: run_20261025_193002
Project root: $PROJECT_ROOT

Purpose:
Find the source artifacts, schema references, or archived inputs needed to
reconstruct the missing yemen_weekly_model_ready.csv and yemen_weekly_event_panel.csv.

Summary:
- Files inventoried: 911
- CSV files sampled: 685
- Parquet files profiled: 0
- Text lineage hits: 12
- ZIP archives checked: 80
- Relevant archive members: 157
- Exact target filenames found: 0

Files:
- phase10a_source_file_inventory.csv: inventory of project files
- phase10a_csv_source_profiles.csv: CSV headers and small row samples
- phase10a_parquet_source_profiles.csv: Parquet profiles when readable
- phase10a_model_panel_lineage_text_hits.csv: text references to old panel names
- phase10a_archive_member_candidates.csv: relevant members inside ZIP archives
- phase10a_source_lineage_summary.json: compact summary and high-score candidates

Interpretation caution:
Candidate files are leads, not approved substitutes. Check source lineage, date
coverage, unit of observation, targets and feature definitions before rebuilding.
No raw source was modified.
