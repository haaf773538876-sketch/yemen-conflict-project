PHASE 9M — GOVERNORATE-WEEK ALIGNMENT & SOURCE-DEPENDENCE AUDIT

Run folder: $PROJECT_ROOT/reports/phase9M_governorate_week_alignment/run_20261024_232535
Comparison support: 365 complete Saturday-Friday weeks,
from 2015-03-28 to 2022-03-19.
Saudi governorate field: Governorate
ACLED admin1 field: admin1
Matched governorates (17): Abyan, Aden, Al Bayda, Al Hudaydah, Al Jawf, Al Mahwit, Amran, Dhamar, Hadramawt, Hajjah, Ibb, Lahij, Marib, Raymah, Sana'a, Shabwah, Taizz

Interpretation and caveats:
- Saudi values count source records per governorate-week; this is not a verified count of individual strikes/munitions.
- ACLED's Air/drone strike metric counts ACLED-coded events under its aggregation rules. The event unit is not identical to a YDP source record.
- ACLED's official Yemen methodology documents a partnership with Yemen Data Project (YDP), including shared reporting material. Therefore the high national association found in earlier phases is not fully independent external validation.
- Week fixed effects absorb common weekly shocks; governorate fixed effects account for stable average differences across governorates. The model remains associational and cannot demonstrate causality or one-to-one event matching.
- Unmapped geography labels remain in the mapping audit and are not silently assigned.
- 2022 includes only the comparison support ending 2022-03-19.
- Raw files and previous phase outputs were not modified.

Official documentation for methodological review:
- ACLED Yemen conflict methodology: https://acleddata.com/methodology/yemen-conflict
- ACLED Air/drone strike definition and aggregation: https://acleddata.com/faq/how-does-acled-code-air-and-drone-strike-events
- ACLED aggregated data structure: https://acleddata.com/use-access/how-use-acleds-aggregated-data
- Yemen Data Project Saudi air war dataset notes: https://yemendataproject.org/data/saudi-air-war-2015-2022

Review these outputs before relying on the results:
- phase9m_governorate_mapping_audit.csv
- phase9m_geographic_correlation_summary.csv
- phase9m_governorate_metrics.csv
- phase9m_two_way_fixed_effects.csv
- phase9m_validation_checks.csv
