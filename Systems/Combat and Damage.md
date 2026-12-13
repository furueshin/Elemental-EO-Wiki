---
tags: [system, combat]
---
# Combat and Damage

- **No type counters**: skill, timing and cooldowns decide fights.
- All damage goes through `CombatRules.damage(humanoid, amount, attacker)`, which applies level, race and trait stats, lifesteal, safe-zone protection and combat state.
- Damage dealt multiplier = (1 + race/trait damage + conditionals) x (1 + 2% per level).
- Damage taken is reduced by race/trait "takes less damage" (floor 20%).

## Combat state
- Starts on dealing or taking damage, lasts **30s** after the last hit, cleared on death.
- In combat: heal 0.25%/s (instead of 1%/s), can't open the menu, can't reset, and the [[Safe Zone]] does not protect you.
- Hits on the [[Training Dummy]] never start combat or lifesteal.
- Leaving the game ends combat (no combat-log penalty yet).

## Targeting rules (for new skills)
Find targets with `ctx.overlap` / `lineBox` / `validTarget`, shoot with `ctx.raycast`, push with `ctx.impulse`. These respect [[Dash]] evasion, the safe zone and the menu box.
See also: [[Status Effects]], [[Endlag and Cooldowns]]
