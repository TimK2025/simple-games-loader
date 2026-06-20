# ADR-006: Save behavior is declared policy; load is symmetric by default

**Status:** Accepted  
**Date:** 2026-06

## Context

Different scenarios have different save requirements. An open world screen should save position. A cutscene should not save position (always replay from the start) but should preserve inventory. A puzzle room might save nothing at all. Hardcoding save logic forces these distinctions into code; making them data keeps them in the content layer.

## Decision

**Save behavior is declared policy.** The default is no saves:

```json
"saveEvents": []
```

Worlds opt into save triggers by declaring which events cause a save:

```json
"saveEvents": ["chest", "door", "rest-point"]
```

Scenarios can override this list, including removing save events the world declared or adding new ones.

**Load is the reverse of save by default.** Whatever fields were written to the save record are restored on load, field by field. No additional logic required.

**Asymmetric load behavior is an explicit override.** When a scenario needs load to differ from save, it declares `loadBehavior` per field:

```json
"loadBehavior": {
  "position":        "fresh",
  "inventory":       "resume",
  "flags":           "resume",
  "runtimeOverrides": "ignore"
}
```

`"fresh"` means ignore the saved value and use the scenario's declared default. `"resume"` means restore the saved value. `"ignore"` means neither save nor restore this field.

**Whether runtime overrides persist is a per-scenario decision.** The default is that runtime overrides are not saved (`"runtimeOverrides": "ignore"` in the default loadBehavior). A scenario that wants underwater slowness to persist across saves explicitly opts in.

## Alternatives considered

**Always save everything** — simple but wrong; not all state should persist across sessions (time-limited power-ups, cutscene progress flags).

**Hardcoded save points** — save triggers are code, not data. Cannot be changed per-scenario without code changes. Conventional in commercial games but violates the content/engine separation principle.

**Separate save and load schemas** — full explicit declaration of what to save and what to restore, independently. Maximum control but verbose; the symmetric default covers the majority of cases.

## Consequences

- A scenario with `saveEvents: []` is a valid, complete scenario — it simply never persists state
- The save record shape is determined by what `saveEvents` actually fired during a session; the loader does not need a fixed save schema
- Cutscenes, tutorials, and one-shot sequences can use `loadBehavior: { position: "fresh" }` to always replay from the beginning while still preserving player inventory
- The atproto record for a save is always a snapshot of exactly what was declared saveable — no surprise fields
