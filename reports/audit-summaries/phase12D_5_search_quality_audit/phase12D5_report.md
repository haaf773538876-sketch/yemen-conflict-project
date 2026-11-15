# Phase 12D.5 — Search Result Quality Audit

## Summary

- phase: 12D.5
- run_id_utc: 20261103T214155Z
- input_article_records: 282
- recent_articles: 31
- historical_articles: 251
- high_relevance_title_candidates: 1
- possible_relevance_recent_candidates: 0
- historical_background_candidates: 6
- weak_relevance_records: 19
- low_relevance_records: 256
- distinct_publishers: 7
- claims_fact_checked: False
- article_contents_independently_verified: False
- relationship_confirmation_performed: False
- original_files_modified: False
- forecasting_outputs_modified: False

## Methodological limitations

- Relevance screening uses headline and URL text only.
- High relevance does not mean the article is accurate.
- A complete article review is still required.
- Historical background is separated from recent reporting.
- Low relevance does not mean the article is false.
- No evidence was automatically deleted or merged.
- No forecasting was performed.
- Original files remain unchanged.

## Output files

- `phase12d5_full_quality_audit.csv`
- `phase12d5_historical_background_candidates.csv`
- `phase12d5_low_relevance_archive.csv`
- `phase12d5_manifest.json`
- `phase12d5_publisher_concentration.csv`
- `phase12d5_query_quality_audit.csv`
- `phase12d5_recent_high_relevance.csv`
- `phase12d5_recent_possible_relevance.csv`
- `phase12d5_relationship_screening.csv`
- `phase12d5_weak_relevance_review.csv`