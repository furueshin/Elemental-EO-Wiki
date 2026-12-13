---
tags: [system, combat]
---
# Endlag and Cooldowns

- Each skill has its own **cooldown** (shown as a draining shade on the skill button).
- **Endlag**: after any skill, a shared recovery (0.4–5.4s, per move) blocks your next cast and slows you to 50%. Dashing is still allowed. Every new move needs an `Endlag` (fallback 1s).
- Channels (Crystal V, Light V, Dark V, Water beam) are busy for their duration + endlag; the cooldown starts when they end.
- Held aims auto-fire after 4s.

Code: `ServerScriptService.ElementalCombatService` (`busyUntil`, `setBusy`), character attribute `EndlagUntil`.
