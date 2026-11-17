# Scaling

Urban Nexus currently runs as batch Python pipelines that produce a governed warehouse and a self-contained HTML explorer for one city. This note covers where it would strain as it grows to more cities, more verticals and more users, and what would change.

## More cities

| Pressure | Where it shows up | Change |
|---|---|---|
| Different local zoning codes | The zoning extraction and scoring step is city-specific | Keep a per-city adapter behind a common interface; constructs and governance stay shared |
| Different jurisdictions and frames | Frame rules depend on local boundaries | Express frame rules as configuration per city, with the same exclusion log format |
| Rebuild time | Every pipeline reruns from raw data | Cache raw API responses (already archived) and rebuild only stages whose inputs changed |

## More verticals

Each vertical adds rules, tools and tests, not new data infrastructure. The main risk is the evaluation suite growing faster than it can run. Tests would be tagged by vertical so a change to one vertical runs its own tests plus a shared core set.

## More users

| Pressure | Where it shows up | Change |
|---|---|---|
| Explorer size | Embedded data makes the HTML file grow with every layer | Serve map layers as vector tiles from a tile server instead of embedding them |
| Chatbot traffic | Local model inference handles one user at a time | Move inference behind the existing OpenAI-compatible interface to a hosted endpoint with a request queue and rate limits |
| Repeated questions | Many residents ask similar questions about the same area | Cache tool outputs per geography and data version; tool outputs are read-only, so caching them is safe |
| Database access | Flat files work for one city | Move the warehouse to PostGIS with spatial indexes on block group geometry |

## Planned load test

Before a public pilot, run a load test against the chatbot endpoint (for example, with Locust) to measure response time and error rate as concurrent users increase, with and without the tool-output cache.
