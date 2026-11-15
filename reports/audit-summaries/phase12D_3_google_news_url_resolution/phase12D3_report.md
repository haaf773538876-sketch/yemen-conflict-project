# Phase 12D.3 — Google News URL Resolution

- Run ID: `20261103T205435Z`
- Decoder version: `0.2.2`

## Results

- Article records: 32
- Unique RSS URLs: 32
- Resolved publisher URLs: 32
- Unresolved URLs: 0
- Publisher domain matches: 32
- Domain differences requiring review: 0

## Limitations

- URL extraction does not verify article contents.
- A domain match does not establish source credibility.
- RSS dates have not been independently verified.
- Publisher syndication may explain some domain differences.
- No claims or geopolitical relationships were confirmed.
- Original data and forecast outputs were not modified.

## Outputs

- `phase12d3_manifest.json`
- `phase12d3_publisher_domain_audit.csv`
- `phase12d3_resolution_failures.csv`
- `phase12d3_resolved_articles.csv`
- `phase12d3_temporal_article_registry.csv`
- `phase12d3_url_resolution_registry.csv`