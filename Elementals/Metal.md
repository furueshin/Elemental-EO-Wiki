---
tags: [elemental, uncommon]
rarity: Uncommon
drop_chance: 6.75
color: "#CBD5E1"
server: MetalSkills
client: MetalFX
---
# Metal Elemental

**Rarity:** [[Rarities#Uncommon|Uncommon]] · **Drop chance:** 6.75% · **EXP from skills:** x1.25 · **Colour:** `#CBD5E1`

Magneto theme: violet magnetic fields, the caster visibly levitates.

## Skills

| Key | Skill | Damage (1 target, before level bonus) | Cooldown | Endlag | Stamina | Reach |
|---|---|---|---|---|---|---|
| Z | **Iron Barrage** | 7, repeats 4 (max 4 hits) | 7s | 1.3s | 15 | Range 100, radius 12 |
| X | **Magnetic Crush** | 4 ticks + 15 | 14s | 2.4s | 20 | Pull 26, burst 22 |
| C | **Repulsion Field** | 16 → 30 charged | 13s | 1.2s | 25 | Radius 26 → 42 |
| V | **Master of Magnetism** | 7 per drop (max 3) + 26 | 30s | 4s | 40 | Radius 34, final 24 |

### Z · Iron Barrage
7 iron rods fired in a spread.

![[Metal Z.gif]]

### X · Magnetic Crush
Pulls enemies into a metal ball, crushes, then bursts.

![[Metal X.gif]]

### C · Repulsion Field
Hold to charge: enemies are dragged into an orbit around you; release blasts them away.

![[Metal C.gif]]

### V · Master of Magnetism
Debris rises, 12 pieces rain down, then a final slam. Slows.

![[Metal V.gif]]

## Showcase

Every skill above has an in-game GIF recorded in Studio against the training dummy (Attachments/Showcase/Metal/).

## Code

- Server gameplay: `ServerScriptService.MetalSkills`
- Client visuals: `ReplicatedStorage.ElementalCombat.MetalFX`
- Numbers: `ReplicatedStorage.ElementalCombat.MoveConfig` → `Elements.Metal`

See also: [[Elementals]], [[Combat and Damage]], [[Stamina]], [[Endlag and Cooldowns]]
