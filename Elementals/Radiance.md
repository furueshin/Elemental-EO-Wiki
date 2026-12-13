---
tags: [elemental, legendary, evolution]
rarity: Legendary
drop_chance: 0
color: "#FFD650"
server: RadianceSkills
client: RadianceFX
evolves_from: Light
---
# Radiance Elemental (Light v2)

**Rarity:** [[Rarities#Legendary|Legendary]] · **Not in summons** · **EXP from skills:** x2.5 · **Colour:** `#FFD650`

Added 2026-12-11, the third evolution and the **first Legendary element**. **The only way to get it:** equip [[Light]] and evolve it at the Altar of Evolution (100 levels + 3,000 Crystal Fragments, see [[Evolutions (v2)]]). The user asked for "10x better VFX and skills than Epic". It was built to be clearly above [[Light]] and [[Dark]] in looks and mechanics, with damage between Epic (98) and Mythical [[Time]] (about 142). Damage is not literally 10x, because that would kill anyone in one hit.

Look: white-gold holy light. **Every cast unfolds wings of light and a halo on the caster.** Everything is flipbook particles and light beams: rings lying on the ground, light pillars, sparks, and glowing cracks of light where a hit lands. Sounds come from Light's bank (Pro Sound Effects / APM), at other pitches.

**Passive · Divine Brand:** every hit adds a brand to the target (up to 3 golden marks circling a halo over their head, 6s). The 3rd brand calls a **Judgment** ray from the sky: +6 damage, at most once every 3s per target.

## Skills

Reworked 2026-12-12 at the user's request: "at least 2 high speed close range skills and 2 high speed range skills". **Z and C are the ranged pair, X and V the close pair.** Every skill locks onto the enemy nearest the aim, so a dash does not simply dodge it.

| Key | Skill | Damage (1 target, before level bonus) | Cooldown | Endlag | Stamina | Reach |
|---|---|---|---|---|---|---|
| Z (range) | **Seraph Lances** | 7 lances x 3.7 (pierce) + Judgment 6 | 5s | 0.55s | 15 | Range 150, width 9, locks within 16 of the aim |
| X (close) | **Dawnbreaker** | 3 dashes x 6 + slam 13 + Judgment 6 | 10s | 0.35s per dash | 20 (once) | Each dash up to 46 + 7 past the enemy, width 14, locks within 20; slam radius 18 |
| C (range) | **Sun Wheel** | 2.2 every 0.11s, grinds 0.95s + slow | 11s | 0.5s | 25 | Range 110, speed 240, locks within 24, radius 11 |
| V (close) | **Thousand Dawns** | 14 cuts (3 each, one per 0.15s per target) + finale 20 + Judgment 6 | 30s | 1.6s | 40 | Radius 45 around you; follows anyone already cut out to 70 |

Measured on the dummy at level 1 (Judgment included): Z 32, X 37, C about 24-26, V 48-54. Biggest three about 117-123 (Epic 98, Time about 142). Through a simulated dash: Z 33, X 32, C 19, V 42.

### Z · Seraph Lances
Seven lances of light form behind you and fire 0.045s apart, about 0.1s after the press. Each lance re-aims at the locked enemy. If they dash, the remaining lances wait it out (up to 0.45s) and fire at where they ended up.

![[Radiance Z.gif]]

### X · Dawnbreaker
You cut through the enemy at light speed and stop behind them, slowing them to 35%. **Press X again within 1.8s, up to twice, to dash again** in any direction, also straight up. With no enemy near the aim it is a plain 38-stud dash, so it also works for chasing or escaping. The third dash ends in a slam with knockback. Walls stop you. A press made too early is kept and used as soon as the last dash is over.

![[Radiance X.gif]]

### C · Sun Wheel
Same idea as before (lock on, stop on the enemy and **grind**, then come back), but more than twice as fast: speed 240 (was 110), chases at 230, and grinds the same damage in 0.95s (was 1.4s). You are free to move the whole time.

![[Radiance C.gif]]

### V · Thousand Dawns
You turn into light for about 1.5s: your body vanishes (held in place, but it can still be damaged) and afterimages cut through everyone within 45 studs, taking turns between enemies. Each cut leaves a line of light in the air. You reappear, the lines flicker, then they all detonate: 20 damage, strong knockback, light pillars, and the ground cracks with light. Dying stops it.

![[Radiance V.gif]]

**Particle pass (2026-12-12, user: "try to all radiance"):** wings, halo, brand marks, rings, pillars and the Sun Wheel itself were still 3D parts; they are now particles and beams, and rock craters became cracks of light. Only the caster's afterimages are still parts. Damage and timing did not change. Textures load before the first cast, and casts more than 450 studs from the camera are not drawn. The caster's own copy of the V finale is smaller so it does not white out their screen.

## Not tested yet
Second real player (being cut, ground or hit as a victim), touch/gamepad (X recast by button), sounds by ear, mobile performance.

## Code
- Server gameplay: `ServerScriptService.RadianceSkills`
- Client visuals: `ReplicatedStorage.ElementalCombat.RadianceFX` (requires `LightFX` and uses its exported pieces)
- Numbers: `ReplicatedStorage.ElementalCombat.MoveConfig` → `Elements.Radiance`
- Backup from before Radiance: `ServerStorage._LegacyBackup.Radiance_v1_2026-12-11`
- Backup from before the speed rework (Halo of Judgment, Sunfall, slower Z and C): `ServerStorage._LegacyBackup.RadianceSpeed_v1_2026-12-12`
- Backup from before the particle pass: `ServerStorage._LegacyBackup.RadianceVFX_v1_2026-12-12`
