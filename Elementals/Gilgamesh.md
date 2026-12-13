---
tags: [elemental, exclusive]
rarity: Mythical
drop_chance: owner only
color: "#FFC440"
server: GilgameshSkills
client: GilgameshFX
---
# Gilgamesh (owner exclusive)

Only the place owner (Godzila4d) can use it: `/give gilgamesh`. Never in the summons, refused for everyone else. Made for flexing and events (2026-12-13). Six skills plus **E**.

## E · Seriousness
Tap E: one step up; at 100% one more tap goes back to 0%. Hold E: back to 0% from anywhere. Damage follows how many swords, chains or cuts the level has (your numbers, 2026-12-13). A gauge over the skill bar shows the level.

| Level | Mood | Look |
|---|---|---|
| 0% | Bored | arms crossed |
| 25% | Amused | golden glow |
| 50% | Interested | full golden armour |
| 75% | Angry | armour off his chest, red markings, golden sky |
| 100% | Serious | Ea turning in his hand, red wind, red sky |

The gates that used to hang behind him were removed at your request; gates now only open for skills.

## Skills

| Key | Skill | One hit | 0% | 25% | 50% | 75% | 100% | Cooldown |
|---|---|---|---|---|---|---|---|---|
| Z | **Gate of Babylon** | 4 per sword | 4 | 16 | 48 | 80 | 160 | 3s |
| X | **Chains of Heaven** | 3 per chain, holds 1.8s | 3 | 6 | 12 | 24 | 48 | 8s |
| C | **Royal Treasure** | 7 per cut | 7 | 14 | 21 | 28 | 42 | 10s |
| V | **Vimana** | 4 per sword, a drop every 0.6s | 4 | 8 | 12 | 20 | 32 | 20s |
| F | **Enuma Elish** | 10 x 8 + 32 | 112 | 112 | 112 | 112 | 112 | 40s |
| G | **Ig-Alima** | damage and radius double every level: 21 / 42 / 84 / 168 / 336 | 4 | 8 | 16 | 32 | 64 | 25s |

V: up to 15s, steer with the movement keys and the camera, press V again to land.

**Serious Gate of Babylon** (100%, from your clip): dusk falls, a dome of hundreds of gates opens round the target and rains gold on it for 2s, fireballs everywhere, one big blast at the end. 40 swords, radius 26, the dome follows the target.

**Enuma Elish charges while you aim** (since 2026-12-13): hold F and the windup runs while the aim follows your cursor; release when it says READY and the beam fires at once. A quick tap also works: it charges while you keep steering, then fires by itself. Dashing cancels it.

**Serious Enuma Elish** (100%, your two clips in one): day turns to night, the clouds wheel round a black eye with a red star; he rises 60 studs while red wind and lightning wrap Ea; a golden sun forms on its tip (3.8s). Then he fires down at the enemy nearest the aim: red-edged beam full of fire for 6s, a white dome (radius 45, everyone inside is hit) with gold rings climbing the beam, and a final blast. The place turns dark only on the screens of players near it, and the day comes back by itself.

Below 100% the beam lasts 3 / 3 / 3.5 / 4s (it was 1.5s) so your sounds have time to play. Same damage.

**Sounds** (your uploads): Z, X, C, V (loops for the whole flight) and one beam sound per level on F. **The 75% beam sound (109509365319807) is not approved by Roblox yet**; until it is, the old beam sound plays there. It switches over by itself.

![[Gilgamesh Z.gif]]
![[Gilgamesh X.gif]]
![[Gilgamesh C.gif]]
![[Gilgamesh V.gif]]
![[Gilgamesh F.gif]]
![[Gilgamesh F side.gif]]
![[Gilgamesh G.gif]]

(The C and G clips are from before the gates were remade.)

## Tested
Solo on a dummy with real casts: Z, X and C at all five levels, G at 0/25/50/100%, V at 100%, F at 0/25/50/100%; the E key going round; dying while Enuma Elish charges. **Not tested:** a second real player, touch/gamepad, real phones, sounds by ear, F at 75%.

## Code
- `ServerScriptService.GilgameshSkills`, `ElementalCombat.GilgameshFX` (`LOOKS` = standing look per level), `StarterPlayerScripts.SeriousnessController` (E key, gauge)
- Who may use it: `MoveConfig.Exclusive`
- Backup before the clips and sounds: `_LegacyBackup.Gilgamesh_v3_2026-12-13`
- Backup before the damage and gate changes: `_LegacyBackup.Gilgamesh_v2_2026-12-13`
- Backup of the shared scripts before it: `_LegacyBackup.Gilgamesh_v1_2026-12-13`
