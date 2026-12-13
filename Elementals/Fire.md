---
tags: [elemental, common]
rarity: Common
drop_chance: 13.375
color: "#FF6A30"
server: FireSkills
client: FireFX
---
# Fire Elemental

**Rarity:** [[Rarities#Common|Common]] · **Drop chance:** 13.375% · **EXP from skills:** x1 · **Colour:** `#FF6A30`

Classic burst damage element. Every hit sets the target burning. Big meteor finisher in the style of Megumin's EXPLOSION.

## Skills

| Key | Skill | Damage (1 target, before level bonus) | Cooldown | Endlag | Stamina | Reach |
|---|---|---|---|---|---|---|
| Z | **Ember Shot** | 15 + burn 6 over 3s | 4.5s | 0.8s | 15 | Projectile, range 130, speed 115 |
| X | **Flame Burst** | 16 → 28 charged, burn 8 → 12 | 9s | 1.2s | 20 | Charge burst, radius 12 → 22 |
| C | **Fire Pillar** | 20 + burn 8 | 11s | 1.3s | 25 | Ground aim, range 90, radius 15 |
| V | **Meteor Crash** | 34 + burn 10 over 4s | 24s | 3s | 40 | Range 120, radius 15 |

### Z · Ember Shot
Fire bolt at the cursor; explodes on impact (radius 17) and burns.

![[Fire Z.gif]]

### X · Flame Burst
Hold to charge (up to 2s), release for a nova around you. Gathers flame first.

![[Fire X.gif]]

### C · Fire Pillar
Magic circle warns the spot, then a pillar of fire erupts (0.5s delay).

![[Fire C.gif]]

### V · Meteor Crash
Chant circles, landing reticle, light pillar and black/white impact frame, then a fireball, mushroom smoke and a crater.

![[Fire V.gif]]

## Showcase

Every skill above has an in-game GIF recorded in Studio against the training dummy (Attachments/Showcase/Fire/).

## Code

- Server gameplay: `ServerScriptService.FireSkills`
- Client visuals: `ReplicatedStorage.ElementalCombat.FireFX`
- Numbers: `ReplicatedStorage.ElementalCombat.MoveConfig` → `Elements.Fire`

See also: [[Elementals]], [[Combat and Damage]], [[Stamina]], [[Endlag and Cooldowns]]
