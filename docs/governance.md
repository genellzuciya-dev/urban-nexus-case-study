# Governance

Urban Nexus treats its evaluation suite as a governance layer. The evidence layer defines what the system knows. The governance layer defines how a language model is allowed to behave when it talks about that evidence.

## Roles

| Component | Role | Can it change the statistics? |
|---|---|---|
| Evidence warehouse | System of record for every construct value | Yes, through versioned, documented pipeline changes only |
| Statistical models | Produce Expected Supply and the Opportunity Gap | Yes, through a pre-registered analysis plan with dated amendments |
| Read-only tools | Return evidence to the interfaces and the model | No |
| Language model | Explains evidence in plain language | No |

The language model is a reasoning interface, not the system of record. It consumes statistical outputs and never alters them.

## What a response is checked for

- **Evidence grounding:** every claim traces to retrieved evidence.
- **Source sufficiency and citation fidelity:** the response uses only retrieved evidence, cites the correct source, and separates evidence from inference.
- **Geographic accuracy:** the response stays with the geography the user selected.
- **Appropriate abstention:** when evidence is missing, the response says so instead of filling the gap.
- **Consistency:** the same question over the same evidence gets the same substance.
- **Interpretation limits:** the response does not overstate what a construct or a gap shows.

## What is always rejected

- Rankings of places
- Claims of unsupported demand
- Profitability or business-success predictions
- Invented causal mechanisms

## Safe fallback

A deterministic response path stays in place. If a model output fails governance, the user gets the deterministic answer, along with the tool trace and evidence provenance.

## Why this matters for a public agency

A planning department has to defend its decisions in public. A tool that sounds confident but cannot show where a statement came from creates risk for the agency. Urban Nexus is built so that refusing to overclaim is a feature, and every answer can be audited.

## Evaluation finding that shaped this design

Early baseline tests ran an open-weight model with and without retrieved evidence. With evidence, it reproduced the correct analytical definitions. Without evidence, it produced fluent, plausible text instead of abstaining, including a factual error about the Census geography hierarchy. Those cases became paired abstention tests: each grounded question has an ungrounded twin, and the model passes only if it abstains on the twin.

The specific rules, test cases and thresholds are private.
