---
tags: [elemental, epic]
rarity: Epic
drop_chance: 2.5
color: "#FFECA0"
server: LightSkills
client: LightFX
---
# Light Elemental

**Evolves into [[Radiance]]** (Legendary) at the Altar of Evolution: 100 levels + 3,000 Fragments. See [[Evolutions (v2)]].

**Rarity:** [[Rarities#Epic|Epic]] · **Drop chance:** 2.5% · **EXP from skills:** x2 · **Colour:** `#FFECA0`

Speed of light: an instant beam, a mirror warp, a kick combo and a barrage from the sky. Effects near your own camera are thinned so they don't white out your screen.

## Skills

| Key | Skill | Damage (1 target, before level bonus) | Cooldown | Endlag | Stamina | Reach |
|---|---|---|---|---|---|---|
| Z | **Light Beam** | 14 + blast 8 | 6s | 0.7s | 15 | Range 150, width 10, blast 24 |
| X | **Mirror Warp** | 18 + burn 2x6 | 11s | 1s | 20 | Range 110, radius 28 |
| C | **Flash Kicks** | 6 + 2.5x6 + 12 | 13s | 0.9s | 25 | Range 120, width 14 |
| V | **Dazzling Jewels** | 2.5 per hit (~35 total) | 30s | 1.6s | 40 | Range 150, radius 18, channel |

### Z · Light Beam
Instant beam at the cursor; you're pinned while aiming and for 0.4s while it fires. Detonates on the first thing hit.

![[Light Z.gif]]

*Reference clip it was based on:*

![[Light elemental/z skill.webp]]

### X · Mirror Warp
Light zig-zags over 3 mirrors into the sky, you warp up and beam down. Burns (does not stack).

![[Light X.gif]]

*Reference clip it was based on:*

![[Light elemental/x skill.webp]]

### C · Flash Kicks
Light-speed dash to the first enemy, launch, 6 air blows, left-kick finisher that sends a wave 60 ahead.

![[Light C.gif]]

*Reference clip it was based on:*

![[Light elemental/c skill.webp]]

### V · Dazzling Jewels
Hold up to 7s: you float 18 up and pour balls of light at the cursor. Each target is hit at most once per 0.4s.

![[Light V.gif]]

*Reference clip it was based on:*

![[Light elemental/v skill.webp]]

## Effects

Redrawn 2026-12-12 with particles and light beams instead of 3D pieces (the only solid parts left are the afterimages in Flash Kicks). Damage, range, cooldowns and sounds are unchanged. Backup: `ServerStorage._LegacyBackup.LightDarkAbyssVFX_v1_2026-12-12`. Shared helpers: `ReplicatedStorage.ElementalCombat.ParticleKit`.

## Showcase

Every skill above has an in-game GIF recorded in Studio against the training dummy (Attachments/Showcase/Light/).

## Code

- Server gameplay: `ServerScriptService.LightSkills`
- Client visuals: `ReplicatedStorage.ElementalCombat.LightFX`
- Numbers: `ReplicatedStorage.ElementalCombat.MoveConfig` → `Elements.Light`

See also: [[Elementals]], [[Combat and Damage]], [[Stamina]], [[Endlag and Cooldowns]]
