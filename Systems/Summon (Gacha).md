---
tags: [system, economy]
---
# Summon (Gacha)

The core RNG loop. Three pools: **Elemental**, **Race**, **Trait**. Each spin costs **1 Crystal**. Rolls happen on the server only.

- Odds per pool sum to 100% ([[Elementals]], [[Races]], [[Traits]] list each item's chance).
- **Store before spinning**: a spin replaces your equipped item of that category forever unless it is in [[Storage]]. The game always asks before replacing.
- **Auto Stop / Auto Skip**: in the Rarity list, tap an item to auto-stop on it, tap again to auto-skip it.
- Rates screen: Summon > Rates shows every item with its buff/passive.
- Elementalist is fusion-only and not in the pool (see [[Evolutions (v2)]]).

## Elemental odds
| Rarity | Items | Each | Total |
|---|---|---|---|
| Common | Fire, Water, Wind, Earth | 13.375% | 53.5% |
| Uncommon | Ice, Nature, Metal, Sand | 6.75% | 27% |
| Rare | Lightning 4.4, Crystal 4.3, Magma 4.3 | | 13% |
| Epic | Light, Dark | 2.5% | 5% |
| Legendary | [[Gravity]] | 1% | 1% |
| Mythical | [[Time]] | 0.5% | 0.5% |

Code: `ReplicatedStorage.EO.Shared.GameData` (`Pools`), screen `EO.Client.Screens.Spin`.
See also: [[Rarities]], [[Economy]]
