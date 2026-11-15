PHASE 8W — BOUNDARY-WEEK & SPIKE COMPOSITION AUDIT

The phase:
- Rebuilt weekly source-record counts from the raw source.
- Compared the reconstructed counts with the Phase 8R weekly panel.
- Flagged incomplete boundary weeks.
- Recalculated the Phase 8U previous-week baseline with and without
  partial boundary test weeks.
- Audited the composition of IQR candidate spike weeks.
- Preserved all underlying source records.

Important interpretation:
- The target is the number of source records per week.
- An IQR spike is a statistical flag, not a confirmed data error.
- Recorded Max Air Raids and casualty values are descriptive source fields;
  their sums must not automatically be treated as verified real-world totals.
- Repeated Incident IDs are flagged for review, not deleted or merged.
- The partial-week sensitivity test quantifies the evaluation effect of
  excluding an incomplete boundary test week.

Source SHA256 verified: True
Weekly counts match Phase 8R: True
Original previous-week MAE: 9.768707
Complete-week previous-week MAE: 9.595890
All validation checks passed: True

Records deleted: 0
Records modified: 0
Datasets merged: False
Production model saved: False
