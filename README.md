# Urban Nexus

**A governed spatial evidence platform for collaborative civic planning**

Urban Nexus is a public-sector planning tool that brings environmental conditions, neighborhood economic data and resident needs into one evidence system. Planners and community members ask questions of the same evidence through two different interfaces. Albuquerque, New Mexico is the first reference implementation.

This repository is a design and engineering case study. It documents the problem, the system design, the decisions and the troubleshooting behind the platform. The production code, construct specifications, indicator weights, model parameters, prompts and evaluation sets are kept private.

> Designed and built by Genell Zuciya, Nexus Lab Space LLC
> Status: active development (see [Status](#status))

<!-- Add a screenshot or demo GIF of the explorer here, saved in media/.
     Do not commit the explorer HTML itself: it embeds data and logic. -->

---

## The problem

Cities often redevelop one parcel at a time. A site is offered, proposals arrive, and a decision is made about that parcel in isolation. The surrounding block's environmental conditions, economic pressures and resident needs are considered unevenly, and the evidence behind each decision is scattered across agencies and file formats.

Urban Nexus addresses the **Collaborative Civic Planning Challenge**: plan holistically, from the conditions of a place and the needs of the people who live there, so that rezoning and reuse decisions help the community thrive.

Three constraints shaped the system:

1. **Public-sector decisions must be auditable.** Every number a planner sees has to trace back to a documented source and a documented transformation.
2. **Generic AI tools produce fluent answers that are not grounded in local evidence.** A planning tool cannot be allowed to invent demand, rank neighborhoods or predict business success.
3. **Planners and residents need different presentations of the same facts.** The statistics never change between audiences, only the way they are explained.

## Design principle

**The model is not the starting point. The governed evidence platform is.**

Most of the work on Urban Nexus was not training an AI. It was building a credible spatial evidence system, establishing what its constructs mean, and defining what a language model is and is not allowed to say about them.

## Architecture

```mermaid
flowchart TD
    A[Public data sources] --> B[Reproducible ingestion pipelines]
    B --> C[Governed evidence warehouse<br/>one fixed analytic frame]
    C --> D[Urban constructs]
    D --> E[Expected Supply models]
    E --> F[Opportunity Gap<br/>expected compared with observed]
    F --> G[Planner lenses]
    G --> H[Life-Centered Synthesis]
    C --> T[Read-only evidence tools]
    F --> T
    T --> P[Planner Workspace]
    T --> Q[Community chatbot]
    H --> P
    R[Governance layer<br/>evaluation suite, rejection rules,<br/>deterministic fallbacks] -.-> T
    R -.-> Q
```

| Layer | Role |
|---|---|
| **Ingestion** | Python pipelines acquire, clean, standardize and spatially join public data. Raw responses are archived for provenance. Every pipeline is reproducible from a clean checkout. |
| **Evidence warehouse** | A single analytic frame of Census block groups within the city's zoning jurisdiction. The warehouse is the only source of truth for construct values. |
| **Urban constructs** | Model-independent measures that describe a place, such as Human Demand, Employment Activity, Economic Capacity, Mobility and Investment Activity. Each construct has written rules for what it can and cannot support. |
| **Expected Supply and Opportunity Gap** | Count models estimate how many neighborhood-serving establishments an area would be expected to have. The Opportunity Gap compares expected with observed supply. It is a diagnostic signal, not a recommendation. |
| **Planner lenses** | Disciplinary views (economic development, living systems and others) that interpret the same evidence from different perspectives. |
| **Life-Centered Synthesis** | Evaluates lens outputs together, looking for interventions with reinforcing social, economic and ecological benefit. Reuse comes first; demolition comes last. |
| **Read-only tools** | The only path from the evidence layer to a language model. Tools expose evidence; they do not rank places or predict outcomes. |
| **Interfaces** | A Planner Workspace with full evidence and lenses, and a plain-language community chatbot. One persistent map; the mode changes presentation, never data. |

## Governance

The evaluation suite is treated as the governance layer over the reasoning system. It separates **what the model knows** (evidence) from **how the model is allowed to behave** (governance). See [docs/governance.md](docs/governance.md).

**Finding from baseline evaluation:** an open-weight model followed retrieved evidence well when grounded, but produced satisfying, unsupported explanations when evidence was missing instead of abstaining. That result shaped the failure taxonomy and the decision to defer fine-tuning until governed training data existed.

## Data sources

All inputs are public:

- U.S. Census American Community Survey (ACS)
- LEHD Origin-Destination Employment Statistics (LODES)
- OpenStreetMap street network
- GTFS transit feeds
- City zoning code (Integrated Development Ordinance) and zoning layers
- Municipal building permits
- Municipal business registrations
- Tree canopy and land cover data

Known limitations are documented rather than hidden. For example, the business registration data captures roughly 85% of active neighborhood-serving storefronts, and that coverage was tested and found to be spatially flat (see [troubleshooting 02](docs/troubleshooting/02-registration-coverage.md)).

## Tech stack

- **Python** with uv-managed environments
- **pandas, GeoPandas** for data engineering and spatial joins
- **statsmodels** for count models
- **Leaflet** for the self-contained map explorer
- **NVIDIA Nemotron** (open weight), behind an OpenAI-compatible interface so the model can be swapped without changing the system. Nemotron 3 Super, served through a hosted provider, writes the chatbot wording today. Nemotron 3 Nano is kept as the base model for governed adapter training (Phase 6). Earlier baselines ran locally through Ollama
- A declarative layer registry that drives the explorer build, with versioned, timestamped outputs

## Roadmap

| Phase | Description | Status |
|---|---|---|
| 1. Platform foundation | Data acquired, cleaned and joined; analytic frame locked; reproducible pipelines and validation reports | Complete |
| 2. Construct development | Constructs defined, kept analytically separate, and tested with diagnostics | Complete |
| 3. Governed reasoning architecture | Evidence roles, evaluation sets, rejection rules, read-only tools | Complete |
| 4. First public vertical (coffee shops) | Deterministic chatbot calling governed tools; baseline LLM evaluations; governance rules accepted as the baseline for later verticals | Complete |
| 5. Vertical expansion | A reusable vertical kit, then additional governed verticals chosen to cover different question types: pharmacy access, bike coverage and connectivity, reuse of long-defunct places, and library or community center access | In progress |
| 6. Multi-vertical adaptation | Small adapter experiments evaluated against untouched test cases and deterministic baselines | Planned |
| 7. Deployment and continued evaluation | Adapted model connected to existing tools with deterministic fallback | Planned |

### Planned addition: terrain and stormwater layer

Albuquerque faces both long-term drought and intense monsoon storms that run off quickly across paved ground and into arroyos. A planned evidence layer will use public LiDAR-derived elevation data to identify where rainwater collects, where runoff concentrates and where drainage may be restricted. Paired with the existing impervious surface and canopy indicators, it will let the Living Systems lens and the Life-Centered Synthesis consider stormwater as both a risk and a resource. The layer will be validated against known flood and drainage conditions before it is treated as governed evidence.

## Status

- Planner Workspace: working prototype. The Economic and Living Systems lenses are working; the Life-Centered Synthesis lens is in development
- Community chatbot: in development
- First vertical (coffee shops): complete; the vertical kit and next verticals are in progress

## Documentation

| Document | Contents |
|---|---|
| [Governance](docs/governance.md) | How the reasoning system is constrained and evaluated |
| [Decision records](docs/decisions/) | Key engineering decisions with context and tradeoffs |
| [Troubleshooting log](docs/troubleshooting/) | Problems encountered, how they were diagnosed and what changed |
| [Scaling](docs/scaling.md) | How the platform would extend to more cities and more users |

## Biological inspiration

Urban Nexus is developed within the Nexus Lab Space biomimicry practice.

**Function:** To self-organize
**Organism:** Namib Desert fairy circles, bare patches ringed by grass that form an evenly spaced pattern across the landscape

Urban Nexus applies the same spatial logic to a city: look at all of its resources at once, see where they are pooled and where they are not, and find where they need to be distributed so that no part of the city is left less able to thrive than another.

The Life's Principles behind the platform:

- **Self-organize**
- **Reshuffle information** (under *Evolve to survive*), as the mechanism that supports locally attuned feedback loops
- **Use feedback loops** (under *Be locally attuned and responsive*)

## Research partnerships

Urban Nexus welcomes research partners whose methods can become governed evidence layers, for example accessibility, mobility or barrier measures at the Census block group level. A partner's metric would enter the platform as one documented layer, with its own provenance, rules and tests, alongside the existing constructs.

Partnership and pilot inquiries: info@nexuslabspace.com. Collaborator hours are offered by invitation through [nexuslabspace.com](https://nexuslabspace.com/contact/?topic=collaboration#inquiry).

## How to cite

Zuciya, G. (2026). *Urban Nexus: A governed spatial evidence platform for collaborative civic planning* [Case study]. Nexus Lab Space LLC. https://github.com/genellzuciya-dev/urban-nexus-case-study. ORCID: [0009-0000-6367-4772](https://orcid.org/0009-0000-6367-4772)

## Contact

Nexus Lab Space LLC
[nexuslabspace.com](https://nexuslabspace.com) · info@nexuslabspace.com

---

© 2026 Nexus Lab Space LLC. All rights reserved. This repository documents the project for portfolio purposes. No license is granted to reproduce the system or its methods. See [NOTICE.md](NOTICE.md).
