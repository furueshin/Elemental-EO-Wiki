---
tags: [elemental, uncommon]
rarity: Uncommon
drop_chance: 6.75
color: "#6EE778"
server: NatureSkills
client: NatureFX
---
# Nature Elemental

**Rarity:** [[Rarities#Uncommon|Uncommon]] · **Drop chance:** 6.75% · **EXP from skills:** x1.25 · **Colour:** `#6EE778`

Grabs, pulls and poison.

## Skills

| Key | Skill | Damage (1 target, before level bonus) | Cooldown | Endlag | Stamina | Reach |
|---|---|---|---|---|---|---|
| Z | **Briar Lash** | 14 + poison 8 over 4s | 7s | 0.9s | 15 | Range 90, width 10 |
| X | **Tentacle Vine** | 6 + 7 + 8 | 18s | 2.2s | 20 | Range 60 |
| C | **Root Rampage** | 9 per surge + 12 final | 18s | 2.6s | 25 | Range 85, width 14 |
| V | **World Tree** | 26 + waves 8 | 26s | 2s | 40 | Hit radius 18, waves to 55 |

### Z · Briar Lash
A thorn whip that pulls the target to you and poisons.

![[Nature Z.gif]]

### X · Tentacle Vine
A vine spins, grabs, slams the target 3 times and throws it.

![[Nature X.gif]]

### C · Root Rampage
0.95s wind-up, then 3 root surges chase enemies (ref: Jujutsu Shenanigans).

![[Nature C.gif]]

### V · World Tree
A giant tree bursts up, then 3 shockwaves roll out to 55. Jump to avoid the waves.

![[Nature V.gif]]

## Showcase

Every skill above has an in-game GIF recorded in Studio against the training dummy (Attachments/Showcase/Nature/).

## Code

- Server gameplay: `ServerScriptService.NatureSkills`
- Client visuals: `ReplicatedStorage.ElementalCombat.NatureFX`
- Numbers: `ReplicatedStorage.ElementalCombat.MoveConfig` → `Elements.Nature`

See also: [[Elementals]], [[Combat and Damage]], [[Stamina]], [[Endlag and Cooldowns]]
