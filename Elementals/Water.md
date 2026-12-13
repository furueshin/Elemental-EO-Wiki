---
tags: [elemental, common]
rarity: Common
drop_chance: 13.375
color: "#4FBEFF"
server: WaterSkills
client: WaterFX
---
# Water Elemental

**Rarity:** [[Rarities#Common|Common]] · **Drop chance:** 13.375% · **EXP from skills:** x1 · **Colour:** `#4FBEFF`

Control element: beams, a prison and a riptide that holds targets. No Water skill moves the caster.

## Skills

| Key | Skill | Damage (1 target, before level bonus) | Cooldown | Endlag | Stamina | Reach |
|---|---|---|---|---|---|---|
| Z | **Hydro Cannon** | Orb 18 / beam 3 per tick | 7s | 0.9s | 15 | Range 75, beam width 8 |
| X | **Aqua Prison** | 26 | 11s | 1.3s | 20 | Range 70 |
| C | **Tidal Surge** | 24 | 12s | 1.5s | 25 | Range 50, radius 18 |
| V | **Riptide** | 5 per 0.5s for 4s | 16s | 2.2s | 40 | Range 60, radius 24 |

### Z · Hydro Cannon
Tap = water orb (18). Hold past 3s = a beam that ticks 3 every 0.25s for 4s. **Grabs** (since 2026-12-13): whoever the beam hits is carried along with it, to wherever the cursor points, and thrown when it ends. Only a dash breaks free (then 1s before they can be grabbed again). Cooldown starts when the beam ends.

![[Water Z.gif]]

### X · Aqua Prison
Traps the first target hit in a water bubble for 2s, then bursts.

![[Water X.gif]]

### C · Tidal Surge
A wave rolls forward along the ground (stops at ledges).

![[Water C.gif]]

### V · Riptide
A whirlpool pulls targets in, spins them low to the core, then throws them out.

![[Water V.gif]]

## Showcase

Every skill above has an in-game GIF recorded in Studio against the training dummy (Attachments/Showcase/Water/).

## Code

- Server gameplay: `ServerScriptService.WaterSkills`
- Client visuals: `ReplicatedStorage.ElementalCombat.WaterFX`
- Numbers: `ReplicatedStorage.ElementalCombat.MoveConfig` → `Elements.Water`

See also: [[Elementals]], [[Combat and Damage]], [[Stamina]], [[Endlag and Cooldowns]]
