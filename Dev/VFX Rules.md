---
tags: [dev, vfx]
---
# VFX Rules (learned the hard way)

- Never put long-lived effects on `Debris` (1000-entry cap destroys the oldest early).
- Use the alpha `FireKitFX.ExploFire1-3` flipbooks for big flames; additive ones wash out or show shards.
- Never override Inferno emitter textures.
- Red Neon over sky reads magenta; keep colour ramps away from deep red.
- Mouse aim: `GetMouseLocation()` + `Camera:ViewportPointToRay`, never `ScreenPointToRay`.
- Thin effects near the caster's own camera so they don't white out the screen.
- Knockback on a standing player needs a short `LinearVelocity`; one `ApplyImpulse` is absorbed by the floor.
- Many effects are far above the part budget (200–360 parts); mobile performance is unmeasured.
- Rarity rule: higher rarity = clearly richer VFX.
