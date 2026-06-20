# ADR-004: Object types form a class hierarchy declared in the world

**Status:** Accepted  
**Date:** 2026-06

## Context

With a unified object model (ADR-003), every object needs to declare its properties. Without some form of inheritance, common objects like enemies, NPCs, and floor tiles would each re-declare the same properties repeatedly, making the world definition verbose and hard to maintain.

## Decision

The world declares a `types` block — a simple class hierarchy where each type can extend another and declare default properties. Objects in the legend reference a type and inherit all its properties, overriding only what they need to change.

```json
"types": {
  "tile":   { "layer": "ground", "static": true },
  "entity": { "layer": "object" },
  "enemy":  { "extends": "entity", "solid": true, "hostile": true },
  "npc":    { "extends": "entity", "solid": true, "interact": true },
  "player": { "extends": "entity", "movement": "inherited" }
}
```

Inheritance is single-level for the PoC (a type extends one other type). The cascade is: type defaults → type's parent defaults → object declaration → scenario override → runtime override.

Scenarios can override type definitions locally. A scenario can declare `"types": { "enemy": { "hostile": false } }` to make all enemies passive in that scenario, without changing the world definition.

## Alternatives considered

**Flat properties on every object** — no inheritance. Maximum explicitness but high verbosity; changing a shared property (e.g. all enemies become solid) requires editing every enemy entry.

**Tag system instead of types** — objects declare a list of tags (`["solid", "hostile", "entity"]`) rather than a type. More flexible for multi-inheritance but less readable and harder to reason about at a glance.

**External schema reference** — types defined in a separate file. Cleaner separation but adds a fetch step and makes the world definition incomplete without it.

## Consequences

- Adding a new shared behavior to all enemies is a one-line change in the types block
- Scenarios have a clean override path for type-level behavior without touching the world definition
- Type hierarchy is intentionally shallow — deep inheritance chains are a known maintenance problem
- The loader resolves the full merged property set for each object before handing it to the engine
