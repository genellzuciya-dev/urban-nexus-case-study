# 02: Registration coverage looked catastrophic

## Symptom

Observed supply comes from municipal business registrations. A first check of how many registrations had usable industry codes showed very low coverage, and worse, coverage was strongly lower in disinvested neighborhoods. If true, the tool would undercount businesses exactly where planners most need accurate counts.

## Hypotheses

1. Uncoded registrations were real storefronts, concentrated in poorer areas.
2. Uncoded registrations were mostly old records that no longer represent open businesses.
3. Duplicates were inflating the uncoded pool.

## Tests

Decomposed the uncoded geocoded records by age, by the type of parcel they sat on, and by name-level duplication. Then spot-checked the survivors against known businesses.

## Root cause

Most uncoded records were stale artifacts from an older registration system conversion. About half sat on residential parcels: older home-based businesses that the coded universe excludes by design. Duplicates were rare. Once those were separated out, coverage was nearly identical across neighborhoods. A real set of uncoded storefronts did remain, including well-known national chains whose renewed registrations were never assigned an industry code.

## Fix

Documented the final limitation in plain terms: roughly 85% of active neighborhood-serving storefronts are captured, and the gap is spatially flat. A both-ways sensitivity check and a name-based classifier were recorded as optional further work.

## Lesson

A scary aggregate is a reason to decompose, not to conclude. Here the alarming pattern was almost entirely a data-history artifact, and the honest limitation that remained was small and unbiased.
