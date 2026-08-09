# Visual Priority Plan — The Last Village

## Top 5 visual problems
(Full detail in [visual_problems.md](visual_problems.md))

1. Every entity is a flat, unshaded circle/rectangle — nothing has volume or form.
2. No shadows anywhere — nothing appears to sit on the ground; the whole scene reads as one flat plane.
3. The background is a solid color fill with a faint grid — no environment, no sense of "a village."
4. No hit/death/impact feedback — combat has zero visual "juice," so shooting doesn't feel satisfying.
5. Pure system-font UI with no icons anywhere — the HUD reads as a debug overlay, not a game interface.

## Top 5 quick wins
(Full detail in [quick_wins.md](quick_wins.md))

1. Replace flat fills with radial gradients on every circular entity (instant sense of volume).
2. Add a soft drop shadow under every entity (instant sense of grounding/depth).
3. Swap the default Arial font for a proper display font across HUD + canvas labels.
4. Add small icons next to Gold, Weapon Level, and HP in the HUD.
5. Style HUD panels and the "Play Again" button with a border, gradient, and shadow instead of flat CSS boxes.

## Top 5 high-impact upgrades
(Full detail in [high_impact_upgrades.md](high_impact_upgrades.md))

1. Procedural environment/decoration layer (trees, rocks, paths) — the single biggest lever on "the world feels empty."
2. Distinct silhouettes for the two enemy types instead of same-shape/different-color circles.
3. A particle system for hits, deaths, gold pickup, and upgrades — makes the core loop feel satisfying.
4. A lighting/atmosphere pass (glow on core/forge/gold, ambient vignette) for a cohesive "village at dusk" mood.
5. A full HUD redesign as a small game-native UI kit (custom panel shapes, animated counters, a real end-game summary screen).

## What should be changed first

**Start with the quick wins, in this order:**

1. **Gradients + shadows on all entities** (quick wins #1–2) — this is the highest ratio of visual transformation to effort in the entire audit, and every other visual pass (particles, lighting) builds on top of entities that already have shading/depth.
2. **Font + HUD panel styling + icons** (quick wins #3–6, #9) — cheap, isolated to CSS/HUD code, zero gameplay risk, and immediately changes the "is this a real game or a prototype" impression on first look.
3. **Hit-flash feedback** (quick win #7) — smallest possible code change that makes the core shoot-loop feel noticeably more responsive.
4. **Win/lose visual distinction + vignette** (quick wins #8, #10) — cheap finishing touches that round out the quick-win pass.

Doing all ten quick wins first is realistic in a single focused session and will make the biggest jump from "prototype" to "polished-looking" per unit of effort. None of them touch gameplay logic, so they carry effectively no risk of introducing bugs.

**Then tackle high-impact upgrades in this order:**

1. **Environment/decoration layer** — do this before the particle system or lighting pass, since it fixes the most visually dominant problem (the empty background) and other passes (lighting, glow) will look better once there's an actual environment to light.
2. **Particle system** — highest gameplay-feel payoff of the high-impact items; directly amplifies the core loop (shoot → kill → loot → upgrade) that the whole game is built around.
3. **Enemy silhouette redesign** — meaningfully improves readability and "creature" feel, but is lower urgency than the environment/particles since color+size already lets players distinguish enemy types functionally.
4. **Lighting/atmosphere pass** — best done after the environment and entity gradient work exist, since glow effects are most effective layered on top of already-shaded elements and a real background.
5. **Full HUD redesign** — lowest urgency of the five; the quick-win HUD styling pass will already carry the UI most of the way to "professional," so a full custom UI kit is a later polish investment rather than something needed to escape the "cheap" impression.

## What can wait until later

- The full HUD redesign (custom panel shapes, animated counters, end-game stats screen) — nice-to-have once the game is otherwise polished, not required to fix the "cheap" impression.
- Fine-grained lighting (day-night cycles, dynamic shadows that move with a light source) — the audit only recommends static/simple glow for now; anything more dynamic is a later-stage investment.
- Enemy silhouette/shape redesign can reasonably wait behind the environment and particle work, since it's a "nice to have more distinct" issue rather than a "currently broken/confusing" one.
- Any consideration of licensed fonts, custom sprite art, or an asset pipeline — explicitly out of scope per the goal of staying single-file/dependency-free; everything recommended here is achievable in Canvas 2D and CSS alone.
