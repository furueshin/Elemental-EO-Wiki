---
tags: [elemental, rare]
rarity: Rare
drop_chance: 4.3
color: "#F096FC"
server: CrystalSkills
client: CrystalFX
---
# Crystal Elemental

**Rarity:** [[Rarities#Rare|Rare]] · **Drop chance:** 4.3% · **EXP from skills:** x1.5 · **Colour:** `#F096FC`

Crystals stay on the field (max 3) and refract your beams. Hits embed shards (max 3 per target, 8s).

## Skills

| Key | Skill | Damage (1 target, before level bonus) | Cooldown | Endlag | Stamina | Reach |
|---|---|---|---|---|---|---|
| Z | **Prism Beam** | 18, splits 11 | 5s | 0.8s | 15 | Range 110 |
| X | **Crystal Bloom** | 17 + slow | 6s | 1s | 20 | Range 70, radius 12 |
| C | **Resonance** | 10 + 18 per crystal + 7 per shard | 10s | 1.1s | 25 | Reach 150 |
| V | **Last Prism** | 1 → 3 per tick | 30s | 1.6s | 40 | Range 110, channel |

### Z · Prism Beam

Charges while you aim (since 2026-12-13): hold the key to charge and steer, release to fire at once. A tap charges, then fires by itself.
A piercing beam. Hitting a crystal bounces light to every other crystal within 120, each firing splits.

![[Crystal Z.gif]]

### X · Crystal Bloom
Crystals burst from the ground and slow; leaves a permanent crystal (4th replaces the oldest).

![[Crystal X.gif]]

### C · Resonance
After 0.6s, all your crystals and shards detonate.

![[Crystal C.gif]]

### V · Last Prism

**Grabs** (since 2026-12-13): whoever the beam hits is carried along with it, to wherever the cursor points, and thrown when it ends. Only a dash breaks free (then 1s before they can be grabbed again).
Hold up to 6s: six spinning beams close into one thick beam (ref: Terraria). Damage ramps 1 → 3 per 0.25s.

![[Crystal V.gif]]

## Showcase

Every skill above has an in-game GIF recorded in Studio against the training dummy (Attachments/Showcase/Crystal/).

## Code

- Server gameplay: `ServerScriptService.CrystalSkills`
- Client visuals: `ReplicatedStorage.ElementalCombat.CrystalFX`
- Numbers: `ReplicatedStorage.ElementalCombat.MoveConfig` → `Elements.Crystal`

See also: [[Elementals]], [[Combat and Damage]], [[Stamina]], [[Endlag and Cooldowns]]
