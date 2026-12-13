---
tags: [elemental, uncommon]
rarity: Uncommon
drop_chance: 6.75
color: "#E8C480"
server: SandSkills
client: SandFX
---
# Sand Elemental

**Rarity:** [[Rarities#Uncommon|Uncommon]] · **Drop chance:** 6.75% · **EXP from skills:** x1.25 · **Colour:** `#E8C480`

Added 2026-12-11 at the user's request as an **Uncommon**: VFX clearly richer than the Common four, on par with Ice/Nature/Metal, weaker than any Rare. Semi high speed PvP (short wind-ups and endlag). The Uncommon total stayed 27%: Ice, Nature, Metal and Sand are 6.75% each.

## Skills

| Key | Skill | Damage (1 target, before level bonus) | Cooldown | Endlag | Stamina | Reach |
|---|---|---|---|---|---|---|
| Z | **Sand Spear** | 18 (+ splash 9 to others) + slow | 6s | 0.8s | 15 | Range 110, blast radius 10 |
| X | **Sand Burial** | 2 x 4 suffocation + 14 blast (others in the blast 8) | 12s | 1.4s | 20 | Steered stream up to 90 from you, 1.8s; blast radius 12 |
| C | **Quicksand Maw** | 2 x 4 ticks + 16 eruption | 14s | 1.5s | 25 | Range 75, pull radius 22, eruption 14 |
| V | **Desert Cataclysm** | 2 x 5 ticks + 18 wave | 26s | 1.4s | 40 | Radius 50 around the caster |

### Z · Sand Spear
Hold to aim (any direction, `Pitch`). Sand spirals into the hand (0.22s), then a sandstone spear flies at the cursor with a dust wake. Impact: dust cloud, spear shards stuck in the ground, small crater; everyone in the cloud is slowed (60% for 1.5s).

![[Sand Z.gif]]

### X · Sand Burial
Revised 2026-12-11 at the user's request ("control a sand, wrap it round the player and suffocate them in a sand ball before exploding it"). Hold to aim, release: a stream of sand clumps pours from your hand and **follows your cursor** for up to 1.8s (speed 80, up to 90 studs from you, hovers about 2 studs over the ground and slides along walls, and slows down to rest on the cursor if you stop moving it). You stand rooted and turn with the cursor while steering. The first enemy it touches is wrapped in a ball of sand, lifted 6 studs and **suffocated** (the ball tightens, 4 squeezes of 2 over 1.2s), then the ball explodes (14 to them, 8 to anyone within 12, knockback). Dashing or being frozen/grabbed drops the stream. If the hold is refused (3s lock immunity) the ball explodes at once. Nothing caught = the sand falls apart.

![[Sand X.gif]]

### C · Quicksand Maw
Ground aim. After 0.3s the ground becomes a sinking whirlpool for 1.6s: anyone within 22 is dragged in a spiral to the middle (`VortexHold`, dash breaks free) and ticks 2 (max 4). Then sandstone fangs and a sand geyser erupt from the centre (radius 14, launch).

![[Sand C.gif]]

### V · Desert Cataclysm
Instant press (0.35s wind-up). A sandstorm wall circles the spot for 2.2s (radius 50): ticks 2 every 0.45s (max 5) and slows. Players inside get a warm sandy haze (runtime-only `Lighting.SandFX_Storm`). Then the storm collapses outward as a sand wave that hits each target once as it passes (18, big knockback). The caster is free to move and act after 1.4s.

![[Sand V.gif]]

## Showcase

Every skill above has an in-game GIF recorded in Studio against the training dummy (Attachments/Showcase/Sand/), 2026-12-11.

## Code

- Server gameplay: `ServerScriptService.SandSkills`
- Client visuals: `ReplicatedStorage.ElementalCombat.SandFX`
- Numbers: `ReplicatedStorage.ElementalCombat.MoveConfig` → `Elements.Sand`
- Backup of the scripts before Sand: `ServerStorage._LegacyBackup.SandElement_v1_2026-12-11`

Sounds reuse IDs already in the game (Earth rock/rumble/avalanche, Ice blizzard wind, Light whoosh); none new.

Verified solo against the dummy (2026-12-11): Z 18, X 22, C 24, V 28. Not yet tested against a second real player or on touch/gamepad.

See also: [[Elementals]], [[Combat and Damage]], [[Stamina]], [[Endlag and Cooldowns]]
