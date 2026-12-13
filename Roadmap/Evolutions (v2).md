---
tags: [roadmap, system]
---
# Evolutions (v2)

**Live since 2026-12-11** (first one: [[Blizzard]], then [[Thunderstorm]], [[Radiance]] and [[Abyss]]; the first fusion, [[Equinox]], on 2026-12-12).

## How to evolve
1. Equip the base element (for example [[Ice]]).
2. Go to the **Altar of Evolution** in the evolve cave ([[Secret Areas]], about -499, 20, -76).
3. Hold **E** on the "Evolve" prompt (1.5s).

The cost is paid on the spot:
- **Levels:** the level requirement is *taken off* your level. Example: Ice → Blizzard needs Level 30, so a Level 50 player ends at Level 20. EXP into the next level is kept.
- **Crystal Fragments:** the price is taken from your fragments.

The equipped element turns into the evolution (same storage slot). If you can't pay, a red message tells you what is missing. An evolution is **one rarity above its base** and is never rolled from summons.

| Base | v2 | Rarity | Level cost | Fragments | Status |
|---|---|---|---|---|---|
| [[Ice]] (Uncommon) | [[Blizzard]] | Rare | 30 | 500 | Live |
| [[Lightning]] (Rare) | [[Thunderstorm]] | Epic | 60 | 1500 | Live |
| [[Light]] (Epic) | [[Radiance]] | Legendary | 100 | 3000 | Live |
| [[Dark]] (Epic) | [[Abyss]] | Legendary | 100 | 3000 | Live |
| [[Angel]] (race) | Seraphim | | | | Planned |
| [[Demon]] (race) | Archdemon | | | | Planned |
| Radiance + Abyss | [[Equinox]] (Altar of Fusion) | Mythical | 0 | 5000 + both elements | Live (2026-12-12) |

## Fusion
Equip one of the two elements, keep the other in Storage, and hold E (2s) on the "Fuse" prompt at the **Altar of Fusion** (0, 422, -2300, through the hidden portal; see [[Secret Areas]]). Both are used up and the equipped slot becomes the fusion. Data: `GameData.Fusions`; code: `fuse()` in `EOPlayerData`. See [[Equinox]].

Also planned in data: **Elementalist**, fusion of Fire, Water, Earth, Wind and Light.

## Adding the next evolution
Add a line to `GameData.Evolutions` (`Base = { To, Levels, Fragments }`) and an entry to `GameData.Evolved` (name, rarity, colour), then build the element like any other (server `<Name>Skills`, client `<Name>FX`, `MoveConfig`, `SHAPED` list, client element list, CastFX theme). The altar code in `ServerScriptService.EOPlayerData` (`evolve`) needs no change.

Testing aid (Studio only): `ServerStorage.EOTestEquip:Invoke(player, "Ice")` equips an element in the save.
