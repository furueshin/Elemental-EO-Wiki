---
tags: [elemental, mythical]
rarity: Mythical
drop_chance: 0.5
color: "#FFCE5C"
server: TimeSkills
client: TimeFX
---
# Time Elemental

**Rarity:** [[Rarities#Mythical|Mythical]] · **Drop chance:** 0.5% · **EXP from skills:** x3 · **Colour:** `#FFCE5C`

The first Mythical elemental (added 2026-12-11). Clockwork gold and cyan time-light: clock faces with roman numerals, spinning gear rims, hands that run backwards, glass time domes that shatter. The strongest element in the game.

User's brief: "must be 20x better than Epic in offence, VFX and skills". Done as **clearly the strongest**, not literally 20x damage (20x would one-shot a level 300 player with 1595 HP).

## Passive: Echo
Most Time hits **replay about 1.2s later at 35% damage** (a small reversed clock flashes on the victim). Only if the target is still a valid target then (dash, safe zone and death all stop it).

## Skills

| Key | Skill | Damage (1 target, before level bonus) | Cooldown | Endlag | Stamina | Reach |
|---|---|---|---|---|---|---|
| Z | **Time Bubbles** | 4 caught + 20 blast + echo = 31 (up to 39-47 with leftover bubbles) | 7s | 0.6s | 15 | Range 120, field 100 wide |
| X | **Rewind** | 12 when caught + 20 on arrival + echo = about 39 | 13s | 0.5s | 20 | Radius 26 around you |
| C | **Time Skip** | 6 x 3.5 + 14 + echo = about 40 | 11s | 0.8s | 25 | Up to 70 in any direction, width 16 |
| V | **Time Stop** | 10 x 2 + 30 + echo = about 60 | 40s | 1.2s | 40 | Radius 60 |

Measured in Studio on the dummy (level 1-2): Z 31-39 (47 at most), X 39 (revised version), C 40.7 (39.9 aimed upward), V about 60.5. Biggest three = about 142 (Epic: 98).

### Z · Time Bubbles
Replaced Chrono Blades on 2026-12-12 (user's idea). Hold to aim a ground circle 100 studs wide, release to throw **10 bubbles, each with a clock ring inside**, spread round the cursor (one on it, 3 near, 6 outside). They land after about 0.4s and drift toward the nearest enemy within 24, at most 18 studs/s.

- **Caught:** 4 damage, lifted off the ground and **frozen about 1.1s** while the clock races from cyan to gold, then the bubble **explodes for 20** (radius 14) with a knockback and a slow.
- Each enemy can only be frozen once per cast. Someone who was frozen in the last 3s cannot be frozen again: they are slowed and the bubble bursts after 0.35s.
- Bubbles nobody touched burst when their 4s are over (8 splash, at most 2 per target).
- If you die, your bubbles disappear.

![[Time Z.gif]]

### X · Rewind
Revised 2026-12-11 at the user's request: the **enemies** are rewound, not you. Instant. A reversed clock sweeps out around you (radius 26). Every enemy inside is caught (12 damage), closed in a bubble of reversed time with a backwards-running clock ring, and **slowly carried back along its own path to exactly where it stood 2.5s ago** (the trip takes 1.5s, with a racing clock sound and a trail of afterimages). On arrival: 20 damage + echo, and a slow. Rewind ignores the 3s freeze immunity (fixed 2026-12-11: after C or V the target used to be hurt but not moved) and finishes the trip even if another freeze lets go mid-way. Only a dash, the safe zone or the menu stops it. Works on players and training dummies (the server records everyone's position 10 times a second).

**Time Mark** (added 2026-12-11, user's request): the last enemy hit by any of your Time skills gets a small gold clock over its head (hands running backwards; you see it through walls). Rewind **always catches your marked enemy, at any distance**, with a thread of time running from you to them, as well as anyone within 26. Hitting a different enemy with a Time skill moves the mark to them. The mark ends when either of you dies or leaves.

![[Time X.gif]]

### C · Time Skip
Hold to aim **in any direction, up and down too** (the torso follows the cursor). A level aim from the ground skips along the floor; anything else goes straight at the cursor, stopping short of walls. Leaves a cut of gold light, a row of clock gates you passed through and a frozen film strip of yourself. Everyone in the path (also someone on the ledge the dash ran into) is frozen in time (a clock ring turning round them) and takes 6 cuts, then a big X slash flings them away.

![[Time C.gif]]

### V · Time Stop
0.6s wind-up: a ground clock grows to 60 studs while the hands race (danger ring). Then a white flash and one giant Time Bubble: a dome with two great clock rings turning slowly through it, a clock in the sky, motes and slivers of glass hanging still in the air, and **the world turns grey** for everyone near. Everyone inside is frozen for 3.2s (this beats the usual 3s lock immunity), taking 10 ticks as the clock ticks, then the hands whirl, the dome shatters into gold and glass light and everyone is blasted out.

Sound (revised again 2026-12-11): the JoJo-style time-stop whoosh leads the wind-up into the stop (only the 1.85-2.98s part of the clip plays: the "ZA WARUDO" voice before it and the voice-like part after it are cut, user's request), with a racing 120 BPM clock under it. At the stop a deep boom bends down and a bell tolls; after a beat a heavy 100 BPM clock ticks until time resumes with a rush, then the glass crunch and boom. The time-stop clip is a fan upload on the Creator Store (asset 125088731669103), not a licensed sound: if it is taken down, swap the `dioStop` id in `TimeFX`. The cut points come from a spectrum measurement (the voice sits in the mid band, the whoosh in the highs), not from listening.

![[Time V.gif]]

## Notes
- Sounds are from Roblox's licensed libraries (Pro Sound Effects, APM). Checked by measured loudness in a playtest, **not listened to by ear yet**.
- Effects pass (2026-12-12): X, C, V and Echo redrawn with particles, light beams and drawn clock dials instead of 3D pieces. Visible 3D parts in a Time Stop: about 27 (was about 356). Frame rate in Studio is about the same as before. Damage, range and cooldowns unchanged. Mobile performance not measured. Backup: `ServerStorage._LegacyBackup.TimeVFX_v1_2026-12-12`.
- Time Bubbles tested solo (2026-12-12): three dummies caught together, a target running out of the field, a simulated dash, the edge of the field, death mid-cast, real Z key. Backup of Chrono Blades: `ServerStorage._LegacyBackup.TimeBubbles_v1_2026-12-12`.
- Not tested: a second real player (how freezing looks to a victim), touch/gamepad.

## Showcase

Every skill above has an in-game GIF recorded in Studio against the training dummy (Attachments/Showcase/Time/), 2026-12-12.

## Code
- Server gameplay: `ServerScriptService.TimeSkills`
- Client visuals: `ReplicatedStorage.ElementalCombat.TimeFX`
- Numbers: `ReplicatedStorage.ElementalCombat.MoveConfig` → `Elements.Time`

See also: [[Elementals]], [[Rarities]], [[Combat and Damage]], [[Status Effects]]
