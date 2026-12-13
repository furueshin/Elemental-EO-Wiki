---
tags: [elemental, legendary]
rarity: Legendary
drop_chance: 1
color: "#9646FF"
server: GravitySkills
client: GravityFX
---
# Gravity Elemental

**Rarity:** [[Rarities#Legendary|Legendary]] · **Drop chance:** 1% · **EXP from skills:** x2.5 · **Colour:** `#9646FF`

Added 2026-12-12, all four skills rebuilt the same day from the owner's own design and reference clips (`refs/`). The first Legendary elemental that can be summoned ([[Radiance]] and [[Abyss]] are evolutions). Look: violet, magenta, lilac and navy bands of bent light, torn-up rock, and one very large burning meteor.

**Passive · Weight:** hits hang small black moons on the target (6s). The 3rd hit crushes them: +6 damage, at most once every 3s per target.

## Skills

| Key | Skill | Damage (1 target, before level bonus) | Cooldown | Endlag | Stamina | Reach |
|---|---|---|---|---|---|---|
| Z | **Repulsion** | 8 + 8 + 12 + Weight 6 | 6s | 0.8s | 15 | 80 long, 15 wide |
| X | **Gravity Launch** | 10 + 3 x 2 + 12 + Weight 6 | 12s | 0.9s | 20 | Up to 110; radius 22; throws 70 studs up |
| C | **Great Meteor** | 26 (tap) to 70 (full hold) in the core, 16 to 35 at the edge, + fire 3 every 0.5s for 2s | 14s, **2 minutes after a full-size meteor** | 0.9s | 25 | Up to 160 (tap) to 320 (full hold); radius 18 to 232 |
| V | **Planetary Collapse** | 2 every 0.5s + 22 (12 outside) + falling rocks 3 each, max 2 + Weight 6 | 32s | 1.6s | 40 | Radius 75 round you |

Measured on the dummy at level 1: Z 34, X 34, C 26 (tap) / 70 + fire (full), V about 46-52.

### Z · Repulsion
Three waves of pushing force race forward as a tunnel of rings, tearing up a wall of rock on both sides. Each wave shoves enemies back; the last one throws them.

![[Gravity Z.gif]]

### X · Gravity Launch
A magic circle opens at the cursor and fires straight up. Everyone in it is thrown into the sky. The circle stays open for 1.5s, so walking into it (or dashing too early) still gets you launched.

![[Gravity X.gif]]

### C · Great Meteor
Shake your hands and a pillar of gravity climbs into the sky; a circle and an alert mark show where the meteor will land. **Hold to make it bigger** (full size after 3s, "METEOR SIZE" on the skill bar, the aim circle grows too). Bigger is slower: a tap lands after 2s, a full hold after **8s**, as a planet 310 studs wide. Smaller ones are burning rocks that burst into a dome of fire for 2 seconds. The explosion is always **1.5x as wide as the meteor** (465 studs at full size) and solid, and burns everyone inside it.

**The full-size meteor has its own look** (from the owner's clip `refs/Gravity elemental/New V skill Looking.mp4`): a slate-blue planet with a white spiral coiling behind it lands, lies there for 0.4s while pink light breaks out, then bursts into a cream sphere centred on the point of impact (flat ground hides its lower half, a cliff edge shows more of it), with white rings and pink lightning that stands for 5 seconds and closes in on itself. It can be seen from across the map. The dome is exactly the damage area. The crater it leaves is just as wide, and stays for a while after a full-size one.

A **full-size** meteor is heard by everyone on the map: wind and jet roar that grow for the whole 8 seconds, then a huge crash. The call is two deep, smooth drum hits ("dun ... dun"); the explosion is the owner's own uploaded sound. It also costs a **2 minute cooldown** (smaller ones keep 14s).

![[Gravity C.gif]]

### V · Planetary Collapse
Clap, pull the hands apart, and a tiny orb floats high above you. Rock and nearby enemies are sucked up to it until it is a giant sphere; it crushes itself, explodes, and rains rock and enemies on the ground. **You cannot be hurt until the explosion**, and you cannot move either.

![[Gravity V.gif]]

## Tested
Solo on three dummies: damage, all four by real key, hold sizes (tap, half, full), enemies dashing (a dash dodges most of Z and buys 0.4s on X and V), dying in the middle of X, C and V (enemies are dropped, a called meteor is cancelled, nothing stays on screen), an attack on the caster during V (0 damage), and the full meteor watched from about 1050 studs away on the lowest graphics level.

**Not tested yet:** a second real player, touch/gamepad, sounds by ear, real phones.

## Code
- Server gameplay: `ServerScriptService.GravitySkills`
- Client visuals: `ReplicatedStorage.ElementalCombat.GravityFX`
- Numbers: `ReplicatedStorage.ElementalCombat.MoveConfig` → `Elements.Gravity`
- Runtime-only: `Lighting.GravityFX_Field` (must be absent in Edit)
- Owner's sounds: `CrashSoundId` (95173673607338); `SummonSoundId` is 0 = the built-in drums (the owner's first clip was 113297775894811) in the Great Meteor line of `MoveConfig` (0 = none).
- Backups: `ServerStorage._LegacyBackup.GravityMaxCast_v1_2026-12-12` (before the long cooldown and map-wide sound), `ServerStorage._LegacyBackup.GravityMeteor_v1_2026-12-12` (smaller meteor, see-through dome), `ServerStorage._LegacyBackup.GravityRef_v1_2026-12-12` (first version: G-Force, Gravity Flip, Slingshot, Planetfall), `Gravity_v1_2026-12-12` (shared scripts before Gravity)
