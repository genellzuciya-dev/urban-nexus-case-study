# 0003: Interface modes change presentation, never data

**Status:** Accepted

## Context

Urban Nexus serves builders, planners and community members. Each audience needs a different level of detail, but if the numbers differed between audiences, trust would break.

## Decision

The explorer has one persistent map and three modes: Builder (full evidence and validation files), Planner (interpretive questions and lenses) and Public (plain-language counts and limitations). A mode switch changes the interface chrome, color accents and explanations. It never changes the data, the class breaks or the masking of out-of-frame areas.

Features whose engines do not exist yet render as visible but disabled entries with status badges, instead of placeholder data.

## Tradeoffs

- Public mode deliberately shows no construct maps, only observed resources and plain-language limitations.
- The build is driven by a declarative layer registry, so adding a layer means adding a registry entry, not editing interface code.
