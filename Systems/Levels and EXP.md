---
tags: [system, progression]
---
# Levels and EXP

- **Max level 300** (no rebirth cap increase). Saves above 300 are clamped; the HUD shows "MAX LEVEL".
- EXP to next level: `50 + level x 10`. Total to reach 300: **463,450 EXP**.
- Each skill cast gives **6 EXP**, multiplied by the elemental's rarity ([[Rarities]]) and Human's +10%.
- Each level-up: **+25 Crystal Fragments**, and stamina refills fully.

## Per level
| Stat | Per level | At level 300 |
|---|---|---|
| Max HP | +5 (base 100) | 1,595 |
| Max stamina | +5 (base 100) | 1,595 |
| Damage | +2% of base | x6.98 |
| Stamina refill | +0.5/s every 5 levels (base 1/s) | 31/s |

Race and trait bonuses apply on top ([[Races]], [[Traits]]).
Dev tool: `ServerStorage.EOGrantExp:Fire(player, amount)`.
Code: `ElementalCombat.PlayerStats`, `ServerScriptService.EOPlayerData`.
