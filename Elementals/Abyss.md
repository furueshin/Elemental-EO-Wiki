---
tags: [elemental, legendary, evolution]
rarity: Legendary
drop_chance: 0
color: "#7030DC"
server: AbyssSkills
client: AbyssFX
evolves_from: Dark
---
# Abyss Elemental (Dark v2)

**Rarity:** [[Rarities#Legendary|Legendary]] · **Not in summons** · **EXP from skills:** x2.5 · **Colour:** `#7030DC`

Added 2026-12-11, the fourth evolution (Legendary, like [[Radiance]]; together they lead to Equinox). **The only way to get it:** equip [[Dark]] and evolve it at the Altar of Evolution (100 levels + 3,000 Crystal Fragments, see [[Evolutions (v2)]]).

Renamed from **Shadow** on 2026-12-12 (user: "if radiance is light and fast, then abyss should be darkness and destruction"). Every hit now **breaks the ground**: giant black spikes, glowing fissures and flying splinters. Look: black silhouettes with deep violet edges (Dark is crimson). Every cast wraps the caster in a tattered cloak with glowing eyes. X and C were rebuilt from the user's references in `refs/abyss elemental/`.

**Built against dashing:** every skill locks onto or follows the enemy nearest your aim, so stepping or dashing out of the reticle does not dodge it. A dash still gives its 0.4s of immunity, and the skill carries on afterwards.

**Passive · Abyssal Hunger:** every hit opens a violet eye over the target's head (up to 3, 6s). On the 3rd, their own shadow bites them: +6 damage, at most once every 3s per target.

## Skills

| Key | Skill | Damage (1 target, before level bonus) | Cooldown | Endlag | Stamina | Reach |
|---|---|---|---|---|---|---|
| Z | **Abyssal Hydra** | 7 strikes x 2.5 + last explosion 8 + Hunger 6 | 6s | 0.7s | 15 | Up to 110; each strike hits the enemy within 18 of the aim (keeps hunting one that dashes out, up to 45); radius 8, last one 16 |
| X | **Abyssal Rend** | about 7 lashes x 2 + crush 14 + Hunger 6 | 11s | 1.8s | 20 | Range 70; locks onto the enemy within 28 of the aim; lash width 8 to each side, crush radius 15 |
| C | **Abyssal Collapse** | 2.5 per 0.3s for 1s + eruption 16 + Hunger 6 | 13s | 0.9s | 25 | Up to 95; hunts the enemy within 28 of the aim; pull radius 28, eruption 21 |
| V | **Eclipse Devourer** | tendrils 2.5 per 0.4s for 2.4s + devour 30 in the core / 12 outside | 30s | 2s | 40 | Up to 95 away, radius 65, core 30 |

Measured on the dummy at level 1, every cast aimed 12 studs to its side (Hunger included): Z 31.5, X 34, C 29.5, V 51.7. Biggest three about 117, the same as Radiance (Epic 98, Time about 142).

### Z · Abyssal Hydra
A black gate opens behind your back and **seven long horned serpents** rise out of it, fanned over your head (0.35s). They strike the target area **one by one**, 0.2s apart, and every bite ends in an explosion (2.5 + slow, radius 8). The seventh lands after a short beat with a much bigger explosion (2.5 + 8, radius 16, knock-back, giant spikes).

- **Hold Z to redirect:** every strike goes to wherever your cursor is at that moment. You stand still while holding.
- **Let go (or just tap):** you are free after 0.7s, and the serpents that are left keep striking your last aim point.
- The whole move takes about 1.9s. It only stops early if you die.

Built 2026-12-12 from the user's idea; it replaces the single Abyssal Serpent (kept in the backup `OrbHydra_v1_2026-12-12`).

![[Abyss Z.gif]]

### X · Abyssal Rend
A black ring tears open around you and **whips lash out at the enemy nearest your aim** for 1.5s (2 each, at most one per 0.2s per target). Whoever is lashed is caught and **reeled in** to just in front of you. The last whips then crush the ground there: 14, knock-back, giant spikes. You walk slowly during it. A dash tears a victim free, but the whips keep following and can catch them again. If you dash, the barrage ends early.

![[Abyss X.gif]]

### C · Abyssal Collapse
A black hole forms over you, then **hunts the enemy nearest your aim** (up to 1.2s of flight) and settles on the ground under them. For 1s it drags in everyone within 28, rips dark matter out of the ground and crawls after its prey. Then it folds in on itself and **erupts**: 16 within 21, launching them up, with the biggest spikes of the element. You are free to act after 0.9s.

![[Abyss C.gif]]

### V · Eclipse Devourer
A black eclipse rings itself in violet over the area, with eyes opening around it. The world darkens for anyone nearby. For 2.4s, a tendril reaches out of the ground to **every** enemy in the radius-65 area and latches on (2.5 every 0.4s, slow), while they are dragged toward the centre. Then a giant maw of teeth closes in the middle: 30 in the core, 12 to the rest, followed by a violet shock ring, a dark pillar and a crown of spikes.

![[Abyss V.gif]]

## Effects

Redrawn 2026-12-12 with particles and light beams instead of 3D pieces (serpents, whips, spikes, teeth and arms are black beams with a violet rim; the black hole and the eclipse are looping flipbooks). Damage, range, cooldowns and sounds are unchanged. You see your own serpents half transparent, so they do not hide your target. Backup: `ServerStorage._LegacyBackup.LightDarkAbyssVFX_v1_2026-12-12`. Shared helpers: `ReplicatedStorage.ElementalCombat.ParticleKit`.

## Replaced moves
The user liked Shadow's PvP kit, so the old X and C are kept in the backup `AbyssRename_v1_2026-12-12` and can come back. Shade Step's teleport idea lives on in [[Equinox]] C.

**Umbral Grasp** (a pool chases the enemy, claws hold and slam them): ![[Old Umbral Grasp.gif]]

**Shade Step** (rise behind the enemy, three slashes, finisher): ![[Old Shade Step.gif]]

## Tested
Solo on the dummy: damage, aims 12 studs off target, and a simulated dash (22 studs sideways with 0.4s of immunity) in the middle of every skill; all four still landed (26.5 / 32 / 29.5 / 51.7). Hydra was also cast with the real Z key: tap, hold and redirect in the middle.

**Not tested yet:** second real player (being reeled in, seeing the black hole), touch/gamepad, sounds by ear, mobile performance.

## Code
- Server gameplay: `ServerScriptService.AbyssSkills`
- Client visuals: `ReplicatedStorage.ElementalCombat.AbyssFX` (uses `ParticleKit`, and `HorrorKit` only for the screen dread)
- Numbers: `ReplicatedStorage.ElementalCombat.MoveConfig` → `Elements.Abyss`
- Runtime-only: `Lighting.AbyssFX_Eclipse` (grade during the eclipse; must be absent in Edit)
- Backups: `AbyssRename_v1_2026-12-12` (Shadow as it was before the rename), and before Shadow existed: `ServerStorage._LegacyBackup.Shadow_v1_2026-12-11`
