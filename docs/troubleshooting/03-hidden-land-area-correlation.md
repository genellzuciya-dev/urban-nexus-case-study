# 03: Two constructs correlated through land area alone

## Symptom

Two constructs that should measure different things showed a correlation that did not make sense conceptually.

## Hypotheses

1. The two constructs genuinely move together in Albuquerque.
2. A shared input was carrying the relationship.
3. A per-area indicator was smuggling land area into both.

## Tests

- Dropped indicators one at a time and recomputed the correlation.
- Regressed each per-area indicator on block group land area to see how much of its variance was land area.

## Root cause

One density indicator was mostly a measure of block group size. Because block groups are drawn to hold similar populations, small block groups are dense and large ones are sparse, so the indicator was largely tracking land area. Removing it made the correlation between the two constructs disappear, and it also corrected the direction of a relationship that had been inverted.

## Fix

Removed the indicator from that construct and documented why. For constructs where per-area measurement is the actual concept (for example, street connectivity), the land-area critique does not apply and the indicators stayed.

## Lesson

Per-area measures over units of different sizes carry the size of the unit. Test whether an indicator is measuring the concept or the geography before trusting a correlation.
