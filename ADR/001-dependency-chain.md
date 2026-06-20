# ADR-001: Loader resolves a dependency chain

**Status:** Accepted  
**Date:** 2026-06

## Context

The loader needs to know which engine to run, which world rules apply, and which scenario to load — without hardcoding any of those things. The goal is a single static HTML file that can run any compatible world and scenario.

## Decision

The loader resolves a chain at startup:

```
loader.html → preset-registry → preset → world → scenario
```

Each step is a fetch. Each file in the chain declares the URL of the next. The save record, when present, contains the scenario URL, making the full chain reconstructable from a save alone.

## Alternatives considered

**Flat config in loader.html** — all URLs hardcoded in the loader. Simple but not extensible; changing the world requires editing loader.html.

**Query parameters** — world and scenario passed as URL params. Works for linking but doesn't compose with the save record naturally, and exposes internal URLs in the browser bar.

**Registry-only** — a central registry maps game IDs to all their URLs. Simpler chain but requires a registry update for every new world or scenario, creating a bottleneck.

## Consequences

- The loader can run any world/scenario pair that conforms to the interface contract, including ones written after the loader was deployed
- A save record is self-contained — it carries enough information to reconstruct the full chain without any external index
- Fetch failures anywhere in the chain are caught early and surfaced with clear error messages indicating which step failed
- The preset-registry URL is the one hardcoded thing in the loader, and it is in an explicit config block at the top of loader.html
