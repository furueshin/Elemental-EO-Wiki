---
tags: [system]
---
# Menu and Spawn

- Every new character waits in a black box high above the map (`Workspace.MenuVoid`, y = 2000) with the menu open.
- **PLAY** moves you into the [[Safe Zone]]. Opening the menu or dying sends you back to the box.
- Opening the menu fully heals you; it is refused while in combat.
- Menu buttons: Summon, Storage, Settings, Codes, Update Log.

Code: `ServerScriptService.MenuProtection`, `EO.Client.App`.
