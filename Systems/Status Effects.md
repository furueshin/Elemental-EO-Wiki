---
tags: [system, combat]
---
# Status Effects

| Effect | What it does | Used by |
|---|---|---|
| Slow | Lower move speed for a time (`SpeedFactor`) | Many skills, endlag |
| Burn | Damage over time | Fire, Light X, Magma |
| Poison | Damage over time | Nature Z |
| Chill / Freeze | 3 chills = frozen; frozen hits do 1.5x and free you | Ice |
| Static | Next Lightning hit +6 and arcs | Lightning |
| Rooted | Can't move/jump/dash, can cast | — |
| Frozen | Anchored, can't cast | Ice |
| Grabbed | Anchored, can't cast (used as "stun") | Nature, Light C, Dark X, Magma X |

- After any lock ends you are **immune to new locks for 3s** (ultimates may force through).
- Never use the old `Stunned` state for new crowd control: stunned targets can't be damaged.

Code: `ServerScriptService.StatusEffects`, `VortexHold` (carries/orbits).
