# 01: The coverage screen was backwards

## Symptom

The analytic sample was built with a single rule: keep a block group if enough of its area had scoreable zoning. Reviewing the kept and dropped lists showed two problems that should not happen together:

- A block group on the military base, with essentially no city zoning, was **in** the sample, carrying more than 17,000 jobs.
- Several real employment centers inside the city were **out**.

## Hypotheses

1. The zoning layer had overlapping or missing polygons.
2. Some zoning districts were not being scored, so their land counted as unscoreable.
3. The coverage measure itself was dividing by the wrong area.

## Tests

- Checked the zoning layer for overlapping polygons: none.
- Broke unscoreable land down by district: most of it was site-plan-governed and planned-development districts, not the downtown form-based districts first suspected.
- Recomputed coverage for the problem block groups by hand.

## Root cause

Coverage was measured against the land that had zoning at all, so a sliver with a tiny zoned area that was fully scoreable passed with perfect coverage. Meanwhile, large employment areas with some site-plan land failed. A single screen was answering two different questions: "is this block group in the city's jurisdiction?" and "can we score its zoning?"

## Fix

Split the rule into two screens, in order:

1. **Jurisdiction:** is enough of the block group zoned by the city at all?
2. **Coverage:** of the zoned area, is enough of it scoreable?

Every exclusion is written to a log by category. The new frame retained far more of the city's jobs, population and food-service employment than the old rule, and the final sample changed from 379 to 376 block groups.

## Lesson

Write down the question each filter answers. When one rule is doing two jobs, it will fail at both in ways that look plausible. Reviewing the extremes of a kept list (the largest and the strangest members) catches problems that summary statistics hide.
