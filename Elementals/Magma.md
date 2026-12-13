---
tags: [elemental, rare]
rarity: Rare
drop_chance: 4.3
color: "#FF5C1E"
server: MagmaSkills
client: MagmaFX
---
# Magma Elemental

**Rarity:** [[Rarities#Rare|Rare]] · **Drop chance:** 4.3% · **EXP from skills:** x1.5 · **Colour:** `#FF5C1E`

Cel-shaded lava blobs (dark maroon with hard orange/yellow patches), copied from the user's reference clips. Burns, stuns and a flying magma hound.

## Skills

| Key | Skill | Damage (1 target, before level bonus) | Cooldown | Endlag | Stamina | Reach |
|---|---|---|---|---|---|---|
| Z | **Magma Fist** | 14 + burn 2x3 + puddle 2 per 0.8s | 6s | 0.9s | 15 | Range 100, blast radius 15 |
| X | **Magma Barrage** | 2 per hit (max 9) + burn 2x3, stun 1.5s | 12s | 2.5s | 20 | Range 95, hitbox 7 |
| C | **Magma Eruption** | 20 | 10s | 1s | 25 | Range 85, 6 eruptions, width 22 |
| V | **Magma Hound** | 2.5 x6 ticks + 15 blast (30) | 32s | 5.4s | 40 | Pull radius 24, blast radius 22 |

Balance: Rare. Stronger than Uncommon, weaker than Epic (Light/Dark V do 35).

### Z · Magma Fist
Hold to aim (you're pinned, slightly lifted, torso follows the cursor). A ball grows in your hand and becomes a rolling lava cluster with a flame trail. On impact: flash, two shockwave rings, glowing crater, two lava domes and puddles. **If it reaches max range in the air, the blob falls and splashes where it lands.**

![[Magma Z.gif]]

Shot into the sky (falls and splashes):

![[Magma Z air.gif]]

*Reference clip it was based on:*

![[Magma elemental/z skill.webp]]

### X · Magma Barrage
Hold to aim. After release you stay rooted for the whole barrage (you can't walk away), but your body turns with the cursor and the blobs keep aiming at it. 20 flaming lava blobs over about 2.2s, each splashing with a small ring; they pile into a mound, and when the last one lands the pile bursts (blobs spout out, rings, crater). Burns and stuns (grab lock).

![[Magma X.gif]]

*Reference clip it was based on:*

![[Magma elemental/x skill.webp]]

### C · Magma Eruption
6 crackling rings flash open in a line up to 85 studs, and about 0.25s later pillars of red fire and black smoke erupt one after another with spouting lava blobs and shockwaves, leaving glowing holes. Hold to aim (you're held in place while aiming).

![[Magma C.gif]]

*Reference clip it was based on:*

![[Magma elemental/c skill.webp]]

### V · Magma Hound
Your body disappears into a mass of lava blobs and you fly face-first (speed 50) for 5s toward your cursor (touch/gamepad: where the camera looks), pushed by magma thrusters at your feet that overflow with big lava blobs spilling out behind you, with a lava hound's face (ears, glowing eyes, snapping jaw) in front of you. Anyone within 24 studs is pulled in and burned. At the end the hound explodes: blobs fly in every direction and one smashes into your own camera (this replaced the old dark cut-in screen).

![[Magma V.gif]]

*Reference clip it was based on:*

![[Magma elemental/v skill.webp]]

## Showcase

Every skill above has an in-game GIF recorded in Studio against the training dummy (Attachments/Showcase/Magma/). Re-recorded 2026-12-11 with the current (reworked) skills.

## Code

- Server gameplay: `ServerScriptService.MagmaSkills`
- Client visuals: `ReplicatedStorage.ElementalCombat.MagmaFX`
- Numbers: `ReplicatedStorage.ElementalCombat.MoveConfig` → `Elements.Magma`

See also: [[Elementals]], [[Combat and Damage]], [[Stamina]], [[Endlag and Cooldowns]]
