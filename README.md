# Yemen Conflict Project

**Evidence-driven analysis, prediction, and contextual research on Yemen**

This repository is the public-facing documentation space for a research project that studies Yemen's conflict using structured conflict data, historical and contextual research, quantitative forecasting, and a planned interactive platform.

> **Repository status:** Initial documentation release. This repository does not yet contain the complete source code, Google Colab notebooks, research evidence registry, or source datasets from the main Google Drive workspace.

## Project tracks

### Track 1 — Prediction & Validation
This track develops and evaluates quantitative models for forecasting conflict-event counts over defined time windows. Documented work includes data audits, temporal validation, baseline comparisons, robustness tests, and a preregistered prospective forecast.

**Current status:** A prospective ACLED forecast for **31 October–27 November 2026** was registered and locked. Its evaluation is pending a complete data release covering the target window. The forecast must not be modified retrospectively.

Methods documented in the prediction experiments include persistence and trailing-mean baselines, Ridge Regression, Random Forest, and a simple blend of baseline forecasts. These should not be described as deep-learning models.

### Track 2 — Contextual & Geopolitical Analyst
This track studies the conflict through historical, political, social, economic, geographic, and regional/international dimensions. Its documented foundational workflow includes evidence registration, publication-date review, source-diversity checks, claim adjudication, contextual briefs, and indicator monitoring.

**Current status:** The project owner reports Track 2 as complete at the overall workflow level. The available project records extend beyond Phases 11A–11L through Phase 12E.18K, covering regional-context architecture, evidence-registry integration, geopolitical relationship-gap audits, article discovery/validation, and claim-source reconciliation. Important qualification: the latest Phase 12E.18K report explicitly marks human adjudication as pending; claims remain `PENDING`/`NOT_ADMITTED`, and no final evidence IDs were created. This unresolved evidence-review subtask must not be represented as completed. The selected run reports are being prepared for import; the repository does not yet contain the full source code, notebooks, or complete evidence registry.

### Track 3 — Interactive Intelligence Platform
A planned user-facing platform to explore approved outputs from Tracks 1 and 2 through dashboards, maps, timelines, research records, and scenario reports.

**Current status:** Planned. A functioning application has not yet been committed to this repository.

## Data sources and interpretation

Project work has used or audited ACLED, the Yemen Data Project (YDP), UCDP GED, and a separate UCDP Candidate extract. These sources have different definitions, temporal coverage, and collection methods. Their counts must remain distinguishable and must not be added together as if they measured the same thing.

The original datasets are not included in this initial repository release. Obtain data from the original publishers under their applicable terms and record source version, retrieval date, coverage, transformations, and checksum.

## Research integrity

- Distinguish recorded events, source-reported claims, research findings, model outputs, and analytical interpretations.
- Preserve the information available at each historical forecast origin; do not use later publications as if they were known earlier.
- Do not present association as causation.
- Do not present qualitative scenario assessments as calibrated probabilities.
- Preserve locked forecasts and registered evaluation protocols.
- Document gaps in source coverage; never silently convert missing coverage to zero events.
- Record provenance for each important claim, chart, and model output.

## Repository structure

- `docs/` — project status, data governance, and repository guidance.
- `assets/` — introductory project infographics.
- `track-1-prediction-validation/` — documentation for the quantitative forecasting track.
- `track-2-contextual-analyst/` — documentation for the contextual research track.
- `track-3-interactive-platform/` — roadmap for the planned platform.

## Attribution

**AI Eng. Hasan Al-fatimi**  
**المشرف العام: أ.د خالد الحسيني**

## Publication policy

The repository should remain **Private** while code, data provenance, redistribution permissions, and privacy risks are reviewed. Do not commit API keys, access tokens, account files, raw restricted datasets, or sensitive operational information.
