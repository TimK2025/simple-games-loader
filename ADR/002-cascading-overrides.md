# ADR-002: Defaults cascade down; everything is overridable at every level

**Status:** Accepted  
**Date:** 2026-06

## Context

Game behavior needs to vary across presets, worlds, scenarios, and runtime events — sometimes dramatically (an underwater level, a low-gravity zone, a time-shift sequence). We need a system that makes common cases simple and unusual cases possible without requiring structural changes.

## Decision

Configuration cascades through four levels, with each level only declaring what it changes:

```
preset          ← genre conventions and physics defaults
  + world       ← world-level tuning
    + scenario  ← per-screen tuning
      + runtime ← live overrides from events
```

The active configuration at any moment is a deep merge of all four levels. No key is off-limits at any level — anything declared in a preset can be overridden by a world, scenario, or runtime event.

The loader performs the merge once at scenario load time for the static layers (preset + world + scenario) and maintains a runtime override stack for live changes.

## Alternatives considered

**Fixed override points** — only certain keys are overridable at each level. Simpler to validate but blocks legitimate use cases (an enemy that slows time on death, a scenario where gravity reverses mid-play).

**Flat per-scenario config** — each scenario declares its full configuration. No inheritance. Eliminates cascade complexity but means every scenario re-declares everything, making global changes (adjusting base move speed) require editing every scenario file.

**Preset as hard constraint** — presets define non-overridable core behavior. Rejected because it assumes we can predict which behaviors need to vary, which the underwater/low-gravity/time-shift examples show we cannot.

## Consequences

- A preset captures conventions; a world tunes them; a scenario specializes them; runtime events can do anything
- Adding a new configurable property anywhere requires no architectural changes — just declare it at the appropriate level
- Validation becomes more complex: the loader cannot fully validate a scenario in isolation, only the merged result
- Documentation of what properties exist and what they mean is essential (see world.json type and layer blocks, and preset files)
