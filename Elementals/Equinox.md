---
tags: [elemental, mythical, fusion]
rarity: Mythical
drop_chance: 0
color: "#F0F0F0"
server: EquinoxSkills
client: EquinoxFX
fused_from: [Radiance, Abyss]
---
# Equinox Elemental (Radiance + Abyss)

**Rarity:** [[Rarities#Mythical|Mythical]] · **Not in summons** · **EXP from skills:** x3 · **Colour:** `#F0F0F0`

Added 2026-12-12. It is the **first fusion element** and the second Mythical, after [[Time]]. **The only way to get it:** fuse [[Radiance]] and [[Abyss]] at the Altar of Fusion (see "How to fuse" below). The user asked for "flashy and crazy" moves for a fusion Mythical, so it was built at Time's level: the biggest three skills do about 143 (Time about 142, Legendary about 115).

Look (user, 2026-12-12): "**black and white only, yin and yang, equality, balance, every move is a fusion of radiance quickness and abyss destruction**". White strikes first, fast; black breaks the ground after. A real yin-yang disc is its symbol, and the world itself loses its colour on every finisher. **Every cast gives the caster one white wing, one tattered black wing and a two-tone halo.** Sounds come from Light's and Dark's banks (Pro Sound Effects / APM).

**Passive · Balance:** every hit adds a mark (white and black orbs circling the target's head, up to 3, 6s). On the 3rd, a small yin-yang seal opens under the target and bursts with a light pillar: +8 damage, at most once every 3s per target.

**Design rule (user's, from the [[Radiance]] Sun Wheel feedback):** players dash, so every Equinox skill locks onto the enemy nearest the aim and follows them, with big hitboxes. A dash only buys its 0.4s of immunity.

## How to fuse
1. Equip **Radiance** or **Abyss**, and keep the other one in **Storage**.
2. Go to the **Altar of Fusion** on the far hill (0, 422, -2300), reached through the hidden portal (see [[Secret Areas]]).
3. Hold **E** on the "Fuse" prompt (2s).

It costs **5,000 Crystal Fragments** plus both elements. The one in Storage is used up, and the equipped one turns into Equinox (same slot). Levels are not taken. A red message says what is missing (wrong element, partner not in Storage, not enough fragments). The price is my default and has not been confirmed by the user.

## Skills

| Key | Skill | Damage (1 target, before level bonus) | Cooldown | Endlag | Stamina | Reach |
|---|---|---|---|---|---|---|
| Z (tap) | **Twin Polarity**, 50% black orb | 2 per 0.25s + implosion 15 + Balance 8 | 6s | 0.7s | 15 | Range 124, speed 62; pulls within 22; implosion radius 16 |
| Z (tap) | **Twin Polarity**, 50% white orb | impact 18 + burst 12 | 6s | 0.7s | 15 | Range 170, speed 260; burst radius 15 |
| Z (hold 6s) | **Twin Polarity**, max cast | 2.5 per 0.12s + annihilation 42 + Balance 8 | 6s | 0.7s | 15 | Range 170, speed 165; drags everyone within 38 along; blast radius 30 |
| X | **Yin Yang Seal** | 6 bursts x 3 + implode 18 + Balance 8 | 11s | 1.1s | 20 | Up to 100 away; follows the enemy within 28 of the aim; radius 26 |
| C | **Dusk and Dawn** | 6 cuts x 2.7 + dive 16 + Balance 8 | 12s | 0.9s | 25 | Up to 90; locks onto the enemy within 24 of the aim; dive radius 18 |
| V | **Absolute Balance** | sun/moon shots 2.5 per 0.4s for 3s + collision 36 in the core / 15 outside + Balance 8 | 32s | 2.2s | 40 | Up to 100 away, radius 80, core 36 |

Measured on the dummy at level 1 (Balance included): Z black about 29, white about 31, max cast 55-60 (needs the full 6s hold), X 44, C 40, V 60. Biggest three about 144 with a tapped Z, about 164 with the max cast (Time about 142, Radiance/Abyss about 115).

### Z · Twin Polarity
**Tap: a coin flip.**
- **Black orb (50%)**: big and slow. It homes in on the enemy nearest your aim, drags in everyone within 22, sits on them for 0.6s, then folds in and implodes.
- **White orb (50%)**: shoots forward almost instantly and bursts on the first enemy it touches.

**Hold: the max cast** (user's timing, 2026-12-12):

| Held for | What happens | If you let go now |
|---|---|---|
| 0-3s | rings of light and sparks close in on your left, faster and faster | random orb (like a tap) |
| 3s | the **white orb** ignites on your left | the white orb is thrown |
| 4s | the **black orb** tears open on your right | the black orb is thrown |
| 4-6s | they circle each other, faster and closer, with lightning between them | the black orb is thrown |
| 6s | they collide into one spinning **yin-yang orb** | the max cast |

It fires by itself at 9s. The status line above the skills shows the countdown and the stage. The fused orb is fast *and* pulls: it tears the ground open under its path, sweeps up everyone within 38, carries them along, then swallows itself and erases the area. The world is black and white while it flies.

You stand still and can be hit during the whole hold, so the blast was raised from 26 to 42 (radius 24 to 30) to be worth it.

The orbs are drawn with flipbook particles (electric spheres, halos, black flame, streaks) around a small core, not with solid models (user: "most our vfx rely on 3d model more").

All three orbs steer toward the enemy within 24 of the aim. A dash while you hold cancels the fusion (no cooldown). A victim who dashes free of the pull is not caught again by the same orb, and a dash timed exactly on the hit avoids most of the damage.

Built 2026-12-12 from the user's idea (two opposite orbs colliding into one); it replaces Twin Comets (kept in the backup `OrbHydra_v1_2026-12-12`). The first, faster version of the hold (1.3s) is in `OrbMaxCast_v1_2026-12-12`.

Hold: ![[Equinox Z.gif]]
Black orb: ![[Equinox Z black.gif]]
White orb: ![[Equinox Z white.gif]]

### X · Yin Yang Seal
A huge spinning yin-yang sigil opens and **slides under the enemy nearest your aim** for 0.3s. If they are mid-dash it waits a moment and keeps following. Then it activates: everyone inside is pulled to the centre, and it fires six bursts that alternate between a light pillar and a crown of black spikes, each aimed at someone inside (3 each, radius 9). The sigil spins faster with every burst, folds into a point of shadow and implodes (18, knock-up, cracked ground).

![[Equinox X.gif]]

### C · Dusk and Dawn
You split into a light self and a shadow self and vanish. They **appear on either side of the enemy nearest your aim** and cut across them six times, swapping sides, 0.09s apart (2.7 each, slow). If the target moves, the next cut follows them. Then two giant blades, one white and one black, drive down on them from above (16, radius 18, knock-up, cracked ground). You are anchored during the combo (cannot dash, can be hurt). With nobody near the aim you dive onto the aim point.

![[Equinox C.gif]]

### V · Absolute Balance
A giant yin-yang sigil covers the area (radius 80). A sun and a black moon rise above it and spiral in toward the centre for 3s, while streaks of light and shadow rise from the ground. Everyone inside is pulled inward and slowed, and the sun and moon take turns shooting each of them (2.5 per 0.4s). At the end they collide over the centre: a white flash, a black swallow, then a light pillar and an eruption of spikes, splinters and rings (36 within 36 of the centre, 15 outside, cracked ground). The whole world turns black and white for anyone nearby until the collision is over.

![[Equinox V.gif]]

## Technical
- Server gameplay: `ServerScriptService.EquinoxSkills`
- Client visuals: `ReplicatedStorage.ElementalCombat.EquinoxFX` (uses its own runtime copy of `LightFX`, recoloured to black and white; the original is untouched)
- Numbers: `ReplicatedStorage.ElementalCombat.MoveConfig` → `Elements.Equinox`
- Fusion: `GameData.Fusions` (`{ To, From = {a, b}, Fragments }`); `fuse()` and the "Fuse" prompt in `ServerScriptService.EOPlayerData`. A new fusion only needs a line in `GameData.Fusions` plus an `Evolved` entry.
- Effects pass (2026-12-12): all four skills, the wings and the passive redrawn with particles and light beams instead of 3D pieces. Visible 3D parts in Absolute Balance: about 10 (was about 240). Large effects fade when they are close to the viewer's camera, so the finale does not black out the caster's screen. Damage, range and cooldowns unchanged. Frame rate in Studio about the same as before. Backup: `ServerStorage._LegacyBackup.EquinoxVFX_v1_2026-12-12`.
- Runtime-only: `Lighting.EquinoxFX_Twilight` (removes colour during V and finishers; must be absent in Edit)
- Studio testing aids: `ServerStorage.EOTestEquip:Invoke(player, name)` equips, `ServerStorage.EOTestStore:Invoke(player, name)` puts an element in Storage.
- Backups: `AbyssRename_v1_2026-12-12` (the gold and violet version), and before Equinox existed: `ServerStorage._LegacyBackup.Equinox_v1_2026-12-12`

## Not tested
A second real player (how the cuts and pulls look to a victim), touch/gamepad, sounds by ear, mobile performance, and how the Storage/Rates UI shows a Mythical item that is not in summons.
