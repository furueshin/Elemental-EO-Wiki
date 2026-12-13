---
tags: [system, data]
---
# Saves

- `ServerScriptService.EOPlayerData` saves through **ProfileStore** (session lock, auto-save every 300s, release on leave/shutdown).
- Store `EOPlayerData_v3`, key `p_<UserId>`. Old saves (`EOPlayerData_v2`, `ElementalSpinData_v1`) are imported once and only read.
- New saved fields must be added to `freshData` and `normalize`.
- Never point ProfileStore at an old store (it would overwrite it).
- When publishing a save change: restart all servers.
