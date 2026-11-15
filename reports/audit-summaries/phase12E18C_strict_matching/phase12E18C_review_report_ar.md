
# Phase 12E.18C — Strict Source Matching & Claim-Level Deduplication

Run: 20261105T184003Z

## Inputs
- Baseline evidence rows: 21
- Resource identity rows: 21
- Phase 12E.17 source records: 30
- Phase 12E.17 claim candidates: 36

## Strict URL fields
- Baseline: source_url, normalized_url, source_url_normalized
- Sources: source_url, supporting_source_urls, original_article_urls, normalized_url
- Claims: verified_source_urls, original_article_url

## Results
- Source records with strict baseline match:
  2
- Claims with strict baseline source match:
  2
- Claims matching Phase 12E.17 staged sources:
  34
- Text similarity pairs:
  0

## Interpretation
URL matching is performed only against explicitly designated URL columns.
Text similarity is only a triage mechanism; it does not establish duplicate claims.
All potential matches require manual review.

## Safety
- Registry writes: 0
- Final Evidence IDs created: 0
- Phase 10S modified: False
- Original files modified: False
