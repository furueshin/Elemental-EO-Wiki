---
tags: [dev]
---
# Script Map

| Where | What |
|---|---|
| `ReplicatedStorage.EO.Shared.GameData` | Pools, rarities, economy, levelling, settings, tips, update log |
| `ReplicatedStorage.EO.Client.App` + `Screens/*` | Menu, Spin, Storage, Settings, Codes, Update Log, HUD |
| `ReplicatedStorage.ElementalCombat.MoveConfig` | Every skill's numbers |
| `ReplicatedStorage.ElementalCombat.PlayerStats` | Levels, stamina, races, traits, safe zone |
| `ReplicatedStorage.ElementalCombat.<Name>FX`, `ElementFXKit`, `ElementShapes`, `CastFX`, `CraterFX`, `HorrorKit`, `ElementAudio` | Client visuals and sound |
| `ServerScriptService.ElementalCombatService` | Cast router, cooldowns, endlag, stamina checks |
| `ServerScriptService.<Name>Skills` | Server gameplay per element |
| `ServerScriptService.CombatRules`, `StatusEffects`, `VortexHold`, `CastState` | Damage, CC, carries, holds |
| `ServerScriptService.EOPlayerData` + `ProfileStore` | Saves, codes, rolls |
| `ServerScriptService.PlayerStatsService`, `RaceCosmetics` | Stats and race looks |
| `ServerScriptService.MenuProtection`, `DashService`, `MovementService`, `DummyRespawnService`, `SecretPortalService`, `EODevGiveCommand` | Systems |
| `StarterPlayerScripts.ElementalCombatClient`, `DashController`, `MovementController`, `LocomotionAnimator`, `PortalController`, `CombatResetController` | Client controllers |
| `ServerStorage.MapTools` | Map generator |
| `ServerStorage._LegacyBackup` | Backups before each change ([[Backups]]) |
