# 04: A "seven-digit" industry code

## Symptom

While building per-sector establishment counts, a validation check flagged an industry (NAICS) code with seven digits. NAICS codes have at most six.

## Hypotheses

1. A data-entry typo.
2. A parsing error that stripped a separator.
3. Two codes stored in one field.

## Tests

Pulled the raw record and inspected the exact string.

## Root cause

The field held two codes joined by a comma, a two-digit sector and a three-digit subsector. A numeric cleaning step had removed the punctuation and fused them.

## Fix

The record was a closed business, so it was excluded, and loudly: the build now prints it. A reconciliation assertion was also added so that the total before aggregation, minus records outside the frame, must exactly equal the aggregated total for each sector. A silent join loss can no longer hide in the difference.

## Lesson

Validation checks that "should never fire" are worth writing, because when they do fire they point straight at a hidden assumption. Totals that must reconcile should be asserted in code, not checked by eye.
