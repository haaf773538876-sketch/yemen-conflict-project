PHASE 10F — SOURCE AVAILABILITY / PUBLICATION-LATENCY AUDIT

Purpose: inspect source schemas and metadata for fields that could establish when records became available.
This is an audit-only phase. No models were fitted and no validation/final-test outcomes were read.
Important: event occurrence dates, weekly labels, and dataset release/version metadata do not by themselves prove when each event was publicly available.
Global publication/reporting latency status: NOT VERIFIED.
Checks: 6 PASS, 0 FAIL, 1 NOT_RUN.
The NOT_RUN latency check is intentional pending source-documentation review; it is not a failed programming check.

Files included:
- phase10f_source_field_inventory.csv: inspected column roles and date-parse summaries; no raw event-level values exported.
- phase10f_source_inventory.csv: source paths, hashes, status and sample sizes.
- phase10f_availability_decisions.csv: conservative source-by-source availability decision.
- phase10f_prior_phase_lineage.csv: latest found run directories for Phase 10A–10E.
- phase10f_validation_checks.csv and phase10f_run_manifest.json: audit trail.

No canonical model-ready file was created or overwritten.
