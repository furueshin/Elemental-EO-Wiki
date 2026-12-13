---
tags: [elemental, uncommon]
rarity: Uncommon
drop_chance: 6.75
color: "#A5F3FC"
server: IceSkills
client: IceFX
---
# Ice Elemental

**Rarity:** [[Rarities#Uncommon|Uncommon]] · **Drop chance:** 6.75% · **EXP from skills:** x1.25 · **Colour:** `#A5F3FC`

Control + combo element. **Chill**: Ice hits slow; 3 chills freeze the target. **Shatter**: hitting a frozen target deals 1.5x and frees it.

**Evolves into [[Blizzard]]** (Rare) at the Altar of Evolution: 30 levels + 500 Fragments. See [[Evolutions (v2)]].

## Skills

| Key | Skill | Damage (1 target, before level bonus) | Cooldown | Endlag | Stamina | Reach |
|---|---|---|---|---|---|---|
| Z | **Frost Lance** | 22 + splash 14 | 6s | 1.1s | 15 | Range 120, blast radius 11 |
| X | **Glacier Spikes** | 20 | 10s | 1.5s | 20 | 100 long x 18 wide |
| C | **Frost Wyrm** | 14 + 14 crash | 14s | 1.6s | 25 | Range 85, width 12 |
| V | **Absolute Zero** | 26 + 4s freeze | 28s | 3.2s | 40 | Radius 70, ignores lock immunity |

### Z · Frost Lance
0.45s wind-up, then one huge lance. Wider hit zone close to you, blast on impact.

![[Ice Z.gif]]

### X · Glacier Spikes
A long, wide run of spikes. Chilled targets freeze; others are launched and chilled.

![[Ice X.gif]]

### C · Frost Wyrm
An ice dragon sweeps along the aim, carries whoever it bites, crashes and freezes them.

![[Ice C.gif]]

### V · Absolute Zero
Instant press: 2s automatic charge (you walk at 35%), then everything within 70 freezes for 4s.

![[Ice V.gif]]

## Showcase

Every skill above has an in-game GIF recorded in Studio against the training dummy (Attachments/Showcase/Ice/).

## Code

- Server gameplay: `ServerScriptService.IceSkills`
- Client visuals: `ReplicatedStorage.ElementalCombat.IceFX`
- Numbers: `ReplicatedStorage.ElementalCombat.MoveConfig` → `Elements.Ice`

See also: [[Elementals]], [[Combat and Damage]], [[Stamina]], [[Endlag and Cooldowns]]
