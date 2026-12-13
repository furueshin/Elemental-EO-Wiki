---
tags: [elemental, rare]
rarity: Rare
drop_chance: 4.4
color: "#FAD63C"
server: LightningSkills
client: LightningFX
---
# Lightning Elemental

**Rarity:** [[Rarities#Rare|Rare]] · **Drop chance:** 4.4% · **EXP from skills:** x1.5 · **Colour:** `#FAD63C`

**Evolves into [[Thunderstorm]]** (Epic) at the Altar of Evolution: 60 levels + 1,500 Fragments. See [[Evolutions (v2)]].

**Static**: a hit marks the target for 4s; the next Lightning hit does +6 and arcs 8 to a neighbour.

## Skills

| Key | Skill | Damage (1 target, before level bonus) | Cooldown | Endlag | Stamina | Reach |
|---|---|---|---|---|---|---|
| Z | **Thunder Spear** | 16 + clap 14 | 6s | 0.7s | 15 | Range 110, recast |
| X | **Storm Orb** | 3 per 0.5s + 12 | 16s | 1.3s | 20 | Radius 34 |
| C | **Flash Severance** | 14 + 18 | 12s | 1.2s | 25 | 65 long x 14 wide |
| V | **Kirin Fall** | 6 per bolt (max 2) + 10 + 30 | 34s | 3.8s | 40 | Radius 46 |

### Z · Thunder Spear
Throw a spear that sticks for 3s. Press Z again to blink to it and clap.

![[Lightning Z.gif]]

### X · Storm Orb
An orb flies to the aim point and hovers; 5s zone zaps and slows, then bursts.

![[Lightning X.gif]]

### C · Flash Severance
0.35s iaido stance, you teleport down the line cutting, then the line detonates.

![[Lightning C.gif]]

### V · Kirin Fall
22 warned bolts, two lesser dragons, then the Kirin dives at 3.25s.

![[Lightning V.gif]]

## Showcase

Every skill above has an in-game GIF recorded in Studio against the training dummy (Attachments/Showcase/Lightning/).

## Code

- Server gameplay: `ServerScriptService.LightningSkills`
- Client visuals: `ReplicatedStorage.ElementalCombat.LightningFX`
- Numbers: `ReplicatedStorage.ElementalCombat.MoveConfig` → `Elements.Lightning`

See also: [[Elementals]], [[Combat and Damage]], [[Stamina]], [[Endlag and Cooldowns]]
