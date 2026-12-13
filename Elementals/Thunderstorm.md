---
tags: [elemental, epic, evolution]
rarity: Epic
drop_chance: 0
color: "#78DEFF"
server: ThunderstormSkills
client: ThunderstormFX
evolves_from: Lightning
---
# Thunderstorm Elemental (Lightning v2)

**Rarity:** [[Rarities#Epic|Epic]] · **Not in summons** · **EXP from skills:** x2 · **Colour:** `#78DEFF`

Added 2026-12-11, the second evolution. **The only way to get it:** equip [[Lightning]] and evolve it at the Altar of Evolution (60 levels + 1,500 Crystal Fragments, see [[Evolutions (v2)]]). Lightning is Rare, so its evolution is Epic: the VFX are clearly richer than any Rare, and the damage sits with [[Light]] and [[Dark]].

Look: blue-white bolts with violet and blue sheaths under black-grey storm clouds. Drawn with particles and light beams (see Effects).

**Passive · Supercharge:** every hit charges the target for 4s (violet crackle on their body). Hitting a charged target calls an **Overload** bolt from the sky on them: +3 damage, at most once every 2s per target.

## Skills

| Key | Skill | Damage (1 target, before level bonus) | Cooldown | Endlag | Stamina | Reach |
|---|---|---|---|---|---|---|
| Z | **Chain Bolt** | 20, then hops 9 to up to 3 more enemies | 5s | 0.7s | 15 | Range 130, hops 30 |
| X | **Thunder Cloud** (hold) | bolts 1 each (one per 0.3s per target, faster while held) + beam 10-16 | 12s | 1.2s | 20 | Up to 90 away, cloud radius 16, beam radius 12, hold up to 4s |
| C | **Thunder Cannon** | 6 + 3 every 0.15s for 1.2s, 10 burst at the far end | 14s | 1s | 25 | Beam 140 long, 14 wide, burst radius 16 |
| V | **Thunderstorm** | up to 3 x 3 strikes + 18 Judgement (or 8 chain outside the core) + Overloads | 30s | 2s | 40 | Placed up to 85 away, storm radius 60, core 24 |

Measured on the dummy at level 1: Z 20, X 29 (full 4s hold; 11.5 for a 1s hold), C 27 (target in the beam, not at its end), V 30-33. Biggest three about 89-92 (Epic target about 98).

### Z · Chain Bolt
Hold to aim (any direction). Sparks gather in your hand for 0.12s, then a bolt hits the first enemy on the line and jumps to the nearest enemy within 30, three times (each target once).

![[Thunderstorm Z.gif]]

### X · Thunder Cloud
Reworked 2026-12-11 from the user's reference (`refs/Thunderstrom elemental/x skill.gif`). **Hold X.** An orb flies up from your hand and a storm cloud forms over the enemy nearest your aim (within 14), with a glowing ring under it. While you hold, the cloud drifts after your cursor and rains bolts on enemies inside it: one every 0.3s at first, speeding up to one every 0.06s after 3s. Each bolt does 1 and slows. Release (or after 4s) and a thick lightning beam slams down from the cloud: 10 damage + up to 6 more the longer you held, big knockback, scorched cracks in the ground. You are stuck in place from the moment you cast until the beam has landed, even when you cast in mid-air (you no longer fall during the hold). Stun, freeze, grab or death cancels it with no beam; you cannot dash while stuck.

![[Thunderstorm X.gif]]

### C · Thunder Cannon

Charges while you aim (since 2026-12-13): hold the key to charge and steer, release to fire at once. A tap charges, then fires by itself.
Reworked 2026-12-11 from the user's reference (`refs/Thunderstrom elemental/c skill.webp`). Hold to aim (any direction). A crackling shell charges round you (0.5s), then a huge beam fires forward for 1.2s (stops at walls, up to 140). The first touch deals 6, then 3 every 0.15s while a target stays in it. When the beam ends it bursts at the far end (10, radius 16, knockback). You are rooted while firing. A dash, or your death, cuts the beam with no burst.

![[Thunderstorm C.gif]]

### V · Thunderstorm
Ground aim. A vortex of turning storm clouds with a glowing eye forms over the spot (0.5s), rain pours, and the world darkens for anyone inside. For 3s, 24 warned bolts fall (most on enemies, leading their movement; at most 3 hits per target). Then the **Judgement Bolt** hits the centre (radius 24, big knockback, scorched ground), and chain bolts from the eye strike everyone else in the storm.

![[Thunderstorm V.gif]]

## Effects
Redrawn 2026-12-12 with particles and beams instead of 3D pieces: the clouds are one turning body of smoke particles, bolts are beams. Damage, range, cooldowns and sounds are unchanged. Solid pieces on screen: V about 515 -> 0, X about 350 -> 0, C about 160 -> 0, Z 77 -> 0. Frame rate in Studio: V the same, X, Z and C a few percent lower. Backup: `ServerStorage._LegacyBackup.ThunderstormVFX_v1_2026-12-12`. Shared helpers: `ReplicatedStorage.ElementalCombat.ParticleKit`.

## Notes
- Phone performance is not measured.
- The first X (Thunderclap, a strike + ground arcs) and C (Overcharge aura) were replaced the same day; backup `ServerStorage._LegacyBackup.ThunderstormRef_v1_2026-12-11`.
- Sounds reuse Lightning's and Ice's IDs; not checked by ear.
- Not tested: a second real player, touch/gamepad, mobile performance.
