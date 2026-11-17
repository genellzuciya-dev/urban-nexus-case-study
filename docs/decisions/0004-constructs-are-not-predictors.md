# 0004: Constructs describe places; models select from them

**Status:** Accepted

## Context

Early design documents treated every construct as a predictor in every model. As the framework grew, this blurred two different things: describing a place and predicting one outcome.

## Decision

Three layers are kept separate:

1. **Urban constructs:** a model-independent description of a place.
2. **Model specifications:** each model selects the subset of constructs that fits its outcome. A retail supply model, a park access model and a heat vulnerability model would select different subsets.
3. **Planner reasoning:** how a person interprets a model's result.

Urban Nexus defines the constructs, architecture and methodology. Albuquerque is the first reference implementation.

## Tradeoffs

- Construct documents define the ontology, not a commitment of every construct to every model.
- Any change to an active model's predictors requires a dated amendment to its analysis plan.
