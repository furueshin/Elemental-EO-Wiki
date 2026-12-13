---
tags: [system, dev]
---
# Admin Commands

- `/give <element, race or trait>` in chat. Session-only (rejoin to clear). Allowlist by UserId in `ServerScriptService.EODevGiveCommand` (Godzila4d, bacon0361, Daykullbetz). Evolutions work too: `/give Blizzard`, `/give Thunderstorm`, `/give Radiance`, `/give Abyss`, `/give Equinox`.
- Test attributes on the server: `DevEquippedElement`, `DevEquippedRace`, `DevEquippedTrait`.
- `ServerStorage.EOGrantExp:Fire(player, amount)` grants EXP.
