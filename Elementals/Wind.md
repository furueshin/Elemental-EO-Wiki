---
tags: [elemental, common]
rarity: Common
drop_chance: 13.375
color: "#7EEFC8"
server: WindSkills (X/C/V), generic Z
client: WindFX
---
# Wind Elemental

**Rarity:** [[Rarities#Common|Common]] · **Drop chance:** 13.375% · **EXP from skills:** x1 · **Colour:** `#7EEFC8`

Mobility and crowd control: piercing slashes, a cyclone that carries enemies, and a dive from the sky.

## Skills

| Key | Skill | Damage (1 target, before level bonus) | Cooldown | Endlag | Stamina | Reach |
|---|---|---|---|---|---|---|
| Z | **Gale Cutter** | 19 | 3.4s | 0.7s | 15 | Pierce, range 72, width 12 |
| X | **Cyclone** | 5 per 0.5s for 4s | 10s | 1.4s | 20 | Range 60, radius 13, pull 19 |
| C | **Pressure Burst** | 18 → 32 charged | 8s | 1.2s | 25 | Radius 14 → 28 |
| V | **Skyward Dive** | 24 | 12s | 2.2s | 40 | Range 55, radius 12 |

### Z · Gale Cutter
A piercing wind slash at the cursor. You float slightly and your torso follows the aim.

![[Wind Z.gif]]

### X · Cyclone
A cyclone travels to the aim point, pulls enemies in and orbits them, then flings them.

![[Wind X.gif]]

### C · Pressure Burst
Hold to charge, release a pressure blast around you. Full charge leaves a crater.

![[Wind C.gif]]

### V · Skyward Dive
Launch into the sky, then dive onto the aim point.

![[Wind V.gif]]

## Showcase

Every skill above has an in-game GIF recorded in Studio against the training dummy (Attachments/Showcase/Wind/).

## Code

- Server gameplay: `ServerScriptService.WindSkills`
- Client visuals: `ReplicatedStorage.ElementalCombat.WindFX`
- Numbers: `ReplicatedStorage.ElementalCombat.MoveConfig` → `Elements.Wind`

See also: [[Elementals]], [[Combat and Damage]], [[Stamina]], [[Endlag and Cooldowns]]
