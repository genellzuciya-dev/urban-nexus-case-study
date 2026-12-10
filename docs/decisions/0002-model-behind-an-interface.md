# 0002: The language model sits behind an OpenAI-compatible interface

**Status:** Accepted

## Context

The first AI layer used an open-weight NVIDIA Nemotron model served locally through Ollama. Open-weight models change quickly, and a public agency may require a specific hosting arrangement.

## Options

1. Build directly against one model's API.
2. Put every model call behind a standard OpenAI-compatible interface.

## Decision

Option 2. The enduring commitment is the interface, not the model. Nemotron is documented as the current model, not as the layer itself.

## Tradeoffs

- Swapping models, or moving from local to hosted inference, does not touch the evidence layer or the tools.
- Every model change still has to pass the full governance suite before it is used.
- Model-specific features outside the standard interface are not used.

## Update (November 2026)

The interface held as intended: the chatbot wording layer moved from local inference to a hosted Nemotron 3 Super model without changes to the evidence layer or the tools. Nemotron 3 Nano is kept as the base model for governed adapter training.
