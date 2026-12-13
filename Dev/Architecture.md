---
tags: [dev]
---
# Architecture

- **Server authority**: the server rolls, grants, damages and saves; the client only requests and displays. Validate every remote.
- Skills: client presses → `CastMove` remote → `ElementalCombatService` checks cooldown, endlag, stamina → `<Element>Skills.cast` runs gameplay → `PlayVFX` remote → client `<Element>FX.render` draws it.
- Shaped elements (data-driven aim): `MoveConfig` `Shape` = ray / fan / ground / line / wall / cleave / self.
- Flags in MoveConfig: `Hold`, `Lift`, `Pitch`, `FaceCursor`, `Mobile`, `Channel`, `Recast`, `Attack="ChargeBurst"`.
- Shared motion between server hitboxes and visuals: `ElementalCombat.SkillPaths`.
- Holds and charges: `CastState` (server) + `CastFX` (client, one theme per element).

## Adding an elemental
1. Pool entry in `GameData.Pools.Elemental` (keep totals at 100).
2. Moves + colour in `MoveConfig`.
3. `ServerScriptService.<Name>Skills` and add the name to `SHAPED` in `ElementalCombatService`.
4. `ElementalCombat.<Name>FX` and add the name to the FX list in `ElementalCombatClient`.
5. A `CastFX` theme. Every move needs an `Endlag`.
6. Update log line and a page in [[Elementals]].

Full manual: `docs/STUDIO_BUILD_WORKFLOW.md`. Project notes: `CLAUDE.md`.
