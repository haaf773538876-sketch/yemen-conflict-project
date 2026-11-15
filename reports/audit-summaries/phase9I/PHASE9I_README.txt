PHASE 9I — COMPOSITION-ADJUSTED REPORTING-REGIME AUDIT
=====================================================

Source:
$PROJECT_ROOT/raw_data/yemen_data_project_saudi_airwar_2015_2022_raw.csv

SHA256:
6c77cb1f098ba483f4546e1eebba8ffd3b0ba8ce1f76c7a06b1b8769ef119bf2

Run ID:
20261024_210911

Original source rows:
25055

Valid-date rows:
25054

Weekly records:
25054

Phase 8R reconciliation:
PASS


APPROVED DERIVED MAPPING
------------------------

Hajja -> Hajjah
Hajjah -> Hajjah

The user approved treating these names as the same governorate.

Important:
- This mapping exists only in a derived analysis column.
- The raw source is never rewritten.
- All raw labels remain available in the mapping review file.
- Other governorate names were not merged.
- Main-category labels were retained exactly as recorded.


METHOD
------

Time-of-day Unknown is treated as a binary indicator for the composition
analysis. Blank and recorded-value states are not rewritten in the source.

Primary comparison:
    2015-2019 vs 2020-2022

Sensitivity comparison:
    2015-2019 vs 2021-2022, excluding 2020

Analysis groups:
    Analysis governorate x exact raw main-category label

Minimum group-size sensitivity:
    At least 10, 20, or 50 records in each comparison period.

Only groups present at the required minimum size in both periods
enter the corresponding common-support decomposition.

The Kitagawa decomposition reports:
    - Composition effect
    - Within-group effect

The symmetric decomposition is computed only among common-support groups.
Coverage percentages indicate how much of each period's source records
are represented by those groups.

Direct-standardization results use a pooled reference group composition.


LIMITATIONS
-----------

1. Findings are descriptive; they do not prove a change in reporting policy.
2. Changes in source mix can be correlated with time without being causal.
3. Common-support results apply only to included groups.
4. Low coverage means the decomposition should not be generalized to
   all source records.
5. Unknown is a source label, not proof that an event's time was unknowable.
6. Source-record volume is not a verified count of real-world attacks.
7. No source rows were deleted, merged, or modified.

Outputs:
- phase9i_annual_unknown_rate.csv
- phase9i_period_composition_overall.csv
- phase9i_composition_adjusted_decomposition.csv
- phase9i_common_support_group_details.csv
- phase9i_governorate_mapping_review.csv
- phase9i_hajja_hajjah_merge_sensitivity.csv
- phase9i_validation_checks.csv
