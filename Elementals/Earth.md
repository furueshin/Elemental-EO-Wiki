---
tags: [elemental, common]
rarity: Common
drop_chance: 13.375
color: "#C48C4E"
server: EarthSkills
client: EarthFX
---
# Earth Elemental

**Rarity:** [[Rarities#Common|Common]] · **Drop chance:** 13.375% · **EXP from skills:** x1 · **Colour:** `#C48C4E`

Heavy rock attacks with big knockback.

## Skills

| Key | Skill | Damage (1 target, before level bonus) | Cooldown | Endlag | Stamina | Reach |
|---|---|---|---|---|---|---|
| Z | **Boulder Shot** | 16 | 4.5s | 0.9s | 15 | Range 110, radius 13 |
| X | **Seismic Stomp** | 17 → 30 charged | 9s | 1.2s | 20 | Radius 13 → 24 |
| C | **Fissure** | 19 | 10s | 1.4s | 25 | Range 60, width 9, 3 rows |
| V | **Tectonic Crush** | 34 | 22s | 2.4s | 40 | Range 80, radius 16 |

### Z · Boulder Shot
Throw a boulder that bursts on impact.

![[Earth Z.gif]]

### X · Seismic Stomp
Hold to charge, stomp a quake around you.

![[Earth X.gif]]

### C · Fissure
Three rows of ground cracks rip forward.

![[Earth C.gif]]

### V · Tectonic Crush
Warned area; the ground slams shut after 0.9s.

![[Earth V.gif]]

## Showcase

Every skill above has an in-game GIF recorded in Studio against the training dummy (Attachments/Showcase/Earth/).

## Code

- Server gameplay: `ServerScriptService.EarthSkills`
- Client visuals: `ReplicatedStorage.ElementalCombat.EarthFX`
- Numbers: `ReplicatedStorage.ElementalCombat.MoveConfig` → `Elements.Earth`

See also: [[Elementals]], [[Combat and Damage]], [[Stamina]], [[Endlag and Cooldowns]]
