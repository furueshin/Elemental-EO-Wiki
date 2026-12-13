---
tags: [elemental, rare, evolution]
rarity: Rare
drop_chance: 0
color: "#78C8FF"
server: BlizzardSkills
client: BlizzardFX
evolves_from: Ice
---
# Blizzard Elemental (Ice v2)

**Rarity:** [[Rarities#Rare|Rare]] · **Not in summons** · **EXP from skills:** x1.5 · **Colour:** `#78C8FF`

Added 2026-12-11, the first evolution. **The only way to get it:** equip [[Ice]] and evolve it at the Altar of Evolution (see [[Evolutions (v2)]]). An evolution is one rarity above its base, so Uncommon Ice becomes Rare Blizzard. The VFX are clearly richer than any Uncommon and sit with the other Rares (Lightning, Crystal, Magma), below Epic.

Keeps Ice's **Chill / Shatter** idea: hits chill (slow 70% for 3s), 3 chills freeze for 1.2s, and a Blizzard hit on a frozen target deals 1.5x and breaks the ice. Frozen targets stand inside a cluster of ice crystals.

## Skills

| Key | Skill | Damage (1 target, before level bonus) | Cooldown | Endlag | Stamina | Reach |
|---|---|---|---|---|---|---|
| Z | **Hailstorm Volley** | 3 x 8 (+ splash 4 to others) + chill | 6s | 0.8s | 15 | Range 120, blast radius 8 |
| X | **Frost Cyclone** | 2.5 x 6 while held + 8 + chill | 12s | 1.3s | 20 | Placed up to 80 away, radius 11, steered for 3s |
| C | **Glacial Tomb** | 12 + freeze 1.4s + 18 shatter | 14s | 1.4s | 25 | Range 80, radius 14 |
| V | **Eternal Winter** | 10 burst + 1.5 every 0.5s for 7s | 28s | 1.6s | 40 | Pull 60 around the caster, dome 180 wide (radius 90) |

### Z · Hailstorm Volley
Hold to aim (any direction). Snow swirls round your head (0.2s), then three ice spears fire one after another (0.1s apart) at the cursor with snow trails. Each impact throws up crystals, snow and frost. The first hit of a cast chills.

![[Blizzard Z.gif]]

### X · Frost Cyclone
Reworked 2026-12-11 from the user's reference (`refs/Blizzard elemental/c skill.webp`): "a large and powerful whirlwind made with the hand, stunning and damaging enemies while slightly sending them up; its position is controlled with the cursor". Ground aim (up to 80). After 0.25s a white spiral tornado with a puffy cloud on top and swirling rings on the ground appears there, and for 3s it **follows your cursor** (speed 42, stays within 80 of you). You stand rooted with your hand out while steering (dash ends it). Enemies it touches are caught (`VortexHold`): spun round the core about 6 studs off the ground, unable to act, 2.5 every 0.4s (max 6). At the end the held enemies take 8, are chilled and thrown up and out; the cloud drifts up and fades.

![[Blizzard X.gif]]

### C · Glacial Tomb
Ground aim. A snowflake sigil marks the spot (0.35s), then a cluster of huge ice crystals erupts: 12 damage and everyone inside is **frozen for 1.4s**. Then the tomb explodes (18 and knockback to the entombed, half to anyone who walked in).

![[Blizzard C.gif]]

### V · Eternal Winter
Reworked 2026-12-11 from the user's reference (`refs/Blizzard elemental/V skill.webp`): "charges and sucks in nearby enemies before expanding and summoning a massive snow dome, pushing back enemies, high damage within its boundaries; lasts seven seconds". Instant press: for 1s you charge (slowed) while snow streaks rush in and everyone within 60 is dragged toward you. Then a white burst and a **snow dome** 180 studs wide (radius 90, user's size) springs up: 10 damage and a push back to everyone inside, plus a chill. For **7s** the dome rages: clouds drift round inside its top, each pouring snow; an intense wind (fast white streak arcs, driven wind lines and blowing snow that turn round the dome, howling wind, small gust shakes for players inside); a spinning vortex on the ground: everyone inside takes 1.5 every 0.5s and is slowed (60%). Players inside get a cold grade (runtime-only `Lighting.BlizzardFX_Winter`). You can move and act after 1.6s.

![[Blizzard V.gif]]

## Showcase

Every skill above has an in-game GIF recorded in Studio against the training dummy (Attachments/Showcase/Blizzard/), 2026-12-12.

## Effects
Redrawn 2026-12-12 with particles and beams. Crystals are flat outlined beams, clouds are smoke, the tornado and the dome's wind streaks are curved beams. Damage, range, cooldowns and sounds are unchanged. Solid pieces on screen: V about 164 -> 1 (the clear dome itself), C 111 -> 0, Z 84 -> 0, X 44 -> 0. Frame rate in Studio is about the same. New: anyone inside the dome sees snow driving past their own camera, and snow bursts near the viewer are thinned so they do not white out the screen. Backup: `ServerStorage._LegacyBackup.BlizzardVFX_v1_2026-12-12`.

## Code

- Server gameplay: `ServerScriptService.BlizzardSkills`
- Client visuals: `ReplicatedStorage.ElementalCombat.BlizzardFX` (draws its own frozen victims since 2026-12-12; helpers from `ParticleKit`)
- Numbers: `ReplicatedStorage.ElementalCombat.MoveConfig` → `Elements.Blizzard`
- Item: `GameData.Evolved.Elemental` (Weight 0, never rolled), rule in `GameData.Evolutions`
- Backup of the scripts before Blizzard: `ServerStorage._LegacyBackup.Blizzard_v1_2026-12-11`

Sounds reuse Ice's IDs; none new.

Measured solo on the dummy at level 1 (2026-12-11): Z 24, X 23, C 30, V 31. Biggest three = 84 (Ice about 70, Epic 98). Clouds, streaks and particle rates scale with the dome size.

Backup of the first X (Whiteout Gale) and V (storm + hail + freeze): `ServerStorage._LegacyBackup.BlizzardRef_v1_2026-12-11`. Not yet tested against a second real player or on touch/gamepad.

See also: [[Ice]], [[Evolutions (v2)]], [[Elementals]], [[Status Effects]]
