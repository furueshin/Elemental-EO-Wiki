---
tags: [elemental, epic]
rarity: Epic
drop_chance: 2.5
color: "#8B5CF6"
server: DarkSkills
client: DarkFX
---
# Dark Elemental

**Evolves into [[Abyss]]** (Legendary) at the Altar of Evolution: 100 levels + 3,000 Fragments. See [[Evolutions (v2)]].

**Rarity:** [[Rarities#Epic|Epic]] · **Drop chance:** 2.5% · **EXP from skills:** x2 · **Colour:** `#8B5CF6`

Avatar of Emptiness (Terraria "Wrath of the Gods") style: black silhouettes with crimson edges, big and unforgiving reach.

## Skills

| Key | Skill | Damage (1 target, before level bonus) | Cooldown | Endlag | Stamina | Reach |
|---|---|---|---|---|---|---|
| Z | **Abyssal Thorns** | 5 per row | 14s | 1.2s | 15 | Wall 56 x 10 |
| X | **Void Suction** | 2 rubble + 2 per 0.5s + 20 (bystanders 12) | 22s | 1.5s | 20 | Radius 55, 3.4s |
| C | **Crimson Stars** | 4.5 per hit (max 6) | 13s | 0.8s | 25 | Seek range 120 |
| V | **Flailing Frenzy** | 2.5 per hit (max 14) | 36s | 1.8s | 40 | Radius 24, channel |

### Z · Abyssal Thorns
5 rows of thorns, each under the next enemy within 36 (movement led), 0.55s warning. Slow + small hop.

![[Dark Z.gif]]

*Reference clip it was based on:*

![[Dark elemental/Avatar_otherworldly_thorns_p1_gif_(WOTG).gif]]

### X · Void Suction
A rift pulls everything within 55. Within 8 of the core you're trapped until it explodes.

![[Dark X.gif]]

*Reference clip it was based on:*

![[Dark elemental/Avatar_suction_p1_gif_(WOTG).gif]]

### C · Crimson Stars
8 stars hang on strings, snap and home on enemies.

![[Dark C.gif]]

*Reference clip it was based on:*

![[Dark elemental/Avatar_disgusting_stars_p1_gif_(WOTG).gif]]

### V · Flailing Frenzy
Hold up to 7s: portals open around the cursor and hands strike. Slows.

![[Dark V.gif]]

*Reference clip it was based on:*

![[Dark elemental/Avatar_Flailing_frenzy_p1_(WOTG).gif]]

## Effects

Redrawn 2026-12-12 with particles and light beams instead of 3D pieces (black beams with a wider crimson beam behind them give the outlined silhouettes; the Crimson Stars are still billboards). Damage, range, cooldowns and sounds are unchanged. Backup: `ServerStorage._LegacyBackup.LightDarkAbyssVFX_v1_2026-12-12`. Shared helpers: `ReplicatedStorage.ElementalCombat.ParticleKit`.

## Showcase

Every skill above has an in-game GIF recorded in Studio against the training dummy (Attachments/Showcase/Dark/).

## Code

- Server gameplay: `ServerScriptService.DarkSkills`
- Client visuals: `ReplicatedStorage.ElementalCombat.DarkFX`
- Numbers: `ReplicatedStorage.ElementalCombat.MoveConfig` → `Elements.Dark`

See also: [[Elementals]], [[Combat and Damage]], [[Stamina]], [[Endlag and Cooldowns]]
