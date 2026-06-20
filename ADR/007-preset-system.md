# ADR-007: Genre presets are curated default bundles in a separate versioned registry

**Status:** Accepted  
**Date:** 2026-06

## Context

Different game genres require different physics, input mappings, and camera behaviors that travel together — separating them produces something that feels wrong (a platformer without momentum, a top-down game with gravity). These conventions need to be captured somewhere, versioned, and reusable across worlds.

## Decision

Presets are JSON files that declare the full default configuration for a genre. They live in a `presets/` directory and are registered in `preset-registry.json`.

The registry is a separate file from the loader — it can be updated independently. The loader has a default registry URL in its config block, which can be overridden.

A preset is a **starting point, not a constraint.** Any property declared in a preset can be overridden by the world, scenario, or runtime. The preset captures conventions; it does not enforce them.

Examples of what a preset captures:
- `gravity` (0 for top-down, ~800 for platformer)
- `moveSpeed` default
- `jumpForce` (platformer only)
- `cameraFollow` behavior
- `inputMap` (which keys do what)
- `saveEvents` default (empty — no saves unless world opts in)
- `loadBehavior` default (symmetric)

```json
"preset": "top-down-adventure",
"overrides": {
  "moveSpeed": 120
}
```

## Alternatives considered

**Presets hardcoded in loader.html** — simpler but couples the loader to specific presets; adding a new preset requires changing the loader.

**No presets — worlds declare everything** — maximum flexibility but high verbosity; every world re-declares the same platformer physics from scratch.

**Presets as code (JS modules)** — more powerful (could include behavior, not just data) but breaks the data/engine separation principle and requires a build step or careful module loading.

## Consequences

- Adding a new preset (isometric, dungeon-crawler, point-and-click) requires only a new preset file and a registry entry — the loader does not change
- The registry itself is versioned; worlds reference a specific registry version to guarantee their preset exists and has the expected shape
- Community presets can be loaded by URL using the same mechanism — a world can reference a preset from a third-party registry
- The gap between `top-down-adventure` and a fully custom world is a smooth slope of increasing overrides, not a cliff
