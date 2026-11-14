# Data Governance and Publication Policy

## Principles

1. Keep original research datasets in their authoritative storage location unless redistribution rights are confirmed.
2. Publish metadata, source references, methods, and code where permitted.
3. Keep API keys, passwords, account exports, Kaggle credentials, and access tokens out of Git.
4. Do not upload private, personal, sensitive, or operationally risky information.
5. Distinguish data availability from the absence of recorded events.
6. Preserve each source's original event definitions and coverage.
7. Record retrieval date, source version, checksum, transformations, and known limitations.
8. Retain versioned outputs; do not silently overwrite historical results.

## Source distinctions

ACLED, UCDP GED, UCDP Candidate, and YDP are not interchangeable datasets. They may differ in event definitions, temporal scope, geographic precision, and update schedules. Keep them as separate series unless a documented harmonization method justifies a specific comparison.

## Forecast integrity

The registered prospective ACLED forecast for 31 October–27 November 2026 is locked. Do not update the prediction, change the evaluation protocol, or use partial target-period outcomes for retrospective model selection.

## Suggested exclusions

The repository should exclude:
- Raw large datasets unless licensing and size are reviewed.
- Credentials and local environment files.
- Unreviewed evidence exports containing sensitive fields.
- Temporary caches, intermediate files, and machine-specific paths.
- Any material that the owner does not have permission to redistribute.
