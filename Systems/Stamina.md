---
tags: [system, combat]
---
# Stamina

- Base 100, +5 per level. Refill 1/s, +0.5 every 5 levels (level 20 = 3/s), then race/trait multipliers.
- Skill cost by slot: **Z 15 · X 20 · C 25 · V 40** (Focused trait: -10%). A move may set its own `Stamina` in MoveConfig (none does yet).
- Refill **pauses** while aiming, charging, channelling, during [[Endlag and Cooldowns|endlag]] and while a skill pins you (`SkillActive`).
- Level-up refills stamina fully. The server refuses casts without enough stamina.
- On the skill bar, names dim and the cost turns red when you can't afford it.
