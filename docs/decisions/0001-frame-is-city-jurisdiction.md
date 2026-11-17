# 0001: The analytic frame is the city's zoning jurisdiction

**Status:** Accepted

## Context

The source data covers all of Bernalillo County, but the city's zoning code only applies inside city limits. Parts of the county, including a military base, unincorporated areas and the South Valley, have little or no city zoning. A planning tool that scores those areas against city zoning rules would produce numbers that look real but mean nothing.

## Options

1. Use every block group in the county.
2. Keep block groups with high zoning coverage measured against total area.
3. Screen first for jurisdiction, then measure coverage against zoned area only.

## Decision

Option 3. The frame is the set of block groups that sit meaningfully inside the city's zoning jurisdiction and have enough scoreable zoning to support the analysis.

## Tradeoffs

- The tool cannot speak to the South Valley or unincorporated county. This is stated explicitly in every interface instead of hidden.
- A university campus governed by its own site plan falls outside the frame and is named as an exclusion.
- The frame matches the jurisdiction of the redevelopment agency that would use the tool, which makes it defensible.

See [troubleshooting 01](../troubleshooting/01-backwards-coverage-screen.md) for how this decision was reached.
