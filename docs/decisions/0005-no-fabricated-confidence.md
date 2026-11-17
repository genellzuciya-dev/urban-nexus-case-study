# 0005: No fabricated confidence numbers from the AI layer

**Status:** Accepted

## Context

Language models readily produce statements like "85% likely to succeed." These numbers are not computed from anything, but readers take them as measured.

## Decision

The AI layer never emits confidence percentages or probabilities of its own. Any number it states must come from a governed tool output, with its source.

## Tradeoffs

- Responses can feel less decisive to some users.
- In exchange, every number is traceable, which is the standard a public agency needs.
