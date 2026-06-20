# ADR-005: Named layers map to z-index via a definition block

**Status:** Accepted  
**Date:** 2026-06

## Context

Objects need to render in a defined order (floor below chest below player below UI). Raw z-index numbers work but are opaque — `z: 1` means nothing without knowing what else is at z: 0 and z: 2. They also make insertion difficult: adding a layer between existing ones requires renumbering.

## Decision

The world declares a `layers` block mapping human-readable names to z-index numbers:

```json
"layers": {
  "ground": 0,
  "object": 1,
  "sky":    2,
  "ui":     99
}
```

Objects reference layers by name (`"layer": "ground"`). Numeric z-index remains available as a direct override for cases where an object needs to sit between named layers without those layers being renamed.

Scenarios can add layers the world did not define, or remap existing layer names to different z-index values for that scenario.

## Alternatives considered

**Raw z-index only** — simple, no mapping required. Rejected because numeric z-indexes are opaque and brittle; inserting a new layer requires auditing all existing objects.

**Fixed layer enum** — a hardcoded set of layer names built into the loader. Simpler but not overridable, violating the core philosophy.

**Automatic z-ordering by type** — tiles always below entities always below UI, determined by the type system. Cleaner but removes the ability to place a specific entity below a specific tile (e.g. a shadow effect on the ground layer).

## Consequences

- Layer names are self-documenting in object declarations
- Adding a new layer between `object` (1) and `sky` (2) is a one-line addition to the layers block, not a renumbering exercise
- The gap between `sky` (2) and `ui` (99) is intentional — runtime-added layers (floating damage numbers, speech bubbles) can use values 3–98 without touching the definition block
- Scenarios can remap layer z-values for visual effects (e.g. a dream sequence where the UI layer drops below the object layer)
