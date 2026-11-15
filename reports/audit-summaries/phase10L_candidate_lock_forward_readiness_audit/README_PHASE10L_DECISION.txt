PHASE 10L — CANDIDATE LOCK + FORWARD READINESS AUDIT

Decision: keep the simple blend as a FROZEN RESEARCH CANDIDATE, not an operational model.

Fixed rule:
  prediction = max(0, 0.5 * past-four-week GED events + 0.5 * (4/13) * trailing-13-week GED events)

Phase 10K train-only OOF evidence:
  Blend MAE: 10.255577 across 200 origins
  Persistence MAE: 11.125000
  MAE improvement: 7.815%
  Fold wins: 5/5
  Non-overlap-offset wins: 4/4

Limits:
- This is a deterministic blend of baselines, not a trained ML model.
- Phase 10H's final holdout was already inspected and is consumed for iterative model selection.
- Validation outcomes have also been seen in earlier phases; do not call them untouched.
- GED publication/reporting latency remains unverified.
- The prior coverage audit documents complete official GED week coverage through the week starting 2025-12-22.
- The 2026 UCDP candidate extract is not interchangeable with official GED.
- Current operational readiness: NOT READY for live forecasting based on official GED.

No models were fit. No validation/final-test target values were read by this script.
No canonical files were created or overwritten.
Checks: 11 PASS / 0 FAIL
