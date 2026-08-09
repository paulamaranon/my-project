# High-Impact Upgrades — The Last Village

Bigger-effort changes (roughly an afternoon to a couple of days each) that would most transform the game's perceived quality, without requiring a full redesign or external art pipeline.

## 1. Procedural environment/decoration layer
Generate a fixed set of decorative props once at load (seeded random placement of trees, rocks, bushes, fence posts) drawn as simple layered shapes with their own shadows/gradients, plus a lighter dirt-path texture connecting the core to the forge and tower spots. This is the single biggest lever on the "does the world feel empty" problem — right now `drawGround()` is a flat fill and a grid; turning it into an actual illustrated field/town would likely be the single most visible upgrade in the whole project, more than any per-entity polish.

**Why high-impact, not quick:** requires designing a small palette of prop shapes, a placement/seeding scheme that avoids overlapping gameplay objects (tower spots, core, forge, spawn paths), and layering/z-order work so decoration doesn't visually compete with entities.

## 2. Distinct silhouettes for the two enemy types (and the player)
Move beyond "circle, different color/size" for `drawEnemies`. Give the fast enemy a leaner, angular/triangular silhouette (reads as quick/aggressive) and the tank enemy a hulking, rounded-square/hex silhouette with visible "armor plate" details. Add a simple directional indicator (like the player's gun rectangle) so enemies visibly face their movement direction. This is what turns "colored dots" into "creatures."

**Why high-impact, not quick:** requires actual shape design work (not just a color/gradient swap) and re-testing hit-radius math if silhouette bounding differs from the current circle collision (recommend keeping collision as a circle for simplicity, and only changing the *visual* shape drawn — no gameplay-code changes needed).

## 3. Particle system for hits, deaths, gold pickup, and upgrades
A small reusable particle emitter (a `particles` array + `spawnParticles(x, y, color, count)` + per-frame update/draw, mirroring the existing `floatTexts` pattern already in the codebase) driving:
- Spark burst on bullet impact
- Debris/burst on enemy death
- Coin-sparkle burst on gold pickup
- Radial pulse ring on tower build/upgrade and weapon upgrade

**Why high-impact, not quick:** touches every combat/economy code path (`updateBullets`, `updateEnemies`, `handleWorldClick`) to trigger emissions, plus needs its own update/render pass — more integration work than a single visual tweak, but this is what makes the core shoot-loot-upgrade loop feel satisfying moment-to-moment rather than just mechanically correct.

## 4. Lighting/atmosphere pass (day-night-style ambient lighting + glow)
Add soft glow (`ctx.shadowBlur` + `shadowColor`) to key elements — the town core (warm amber glow, pulsing gently), the forge (flickering orange glow suggesting fire), gold drops (soft yellow glow to draw the eye), and player bullets (thin glow trail). Combine with the vignette from quick wins for a cohesive "torch-lit village at dusk" atmosphere rather than flat daylight-green fill.

**Why high-impact, not quick:** `shadowBlur` is expensive to leave on for every draw call performance-wise, so this needs a deliberate pass to pre-render glow sprites to an offscreen canvas (or limit glow to a handful of key elements) rather than naively enabling shadows everywhere — a real implementation task, not a one-line tweak.

## 5. Full HUD redesign as a game-native UI kit
Beyond fonts/icons/borders (already covered in quick wins), design an actual small UI system: a custom panel shape (e.g. a banner/scroll-style background instead of a rounded rectangle), a custom progress-bar treatment for core HP with segment notches, an animated gold-counter that ticks up/down instead of snapping instantly, and a properly designed end-game screen (banner art, stats summary — enemies killed, gold earned, towers built — instead of one sentence). This is the difference between "styled default UI" (achievable in quick wins) and "UI that looks like it belongs in a shipped game."

**Why high-impact, not quick:** requires actual UI layout/design decisions and touches most of the HTML/CSS in the file plus new state tracking (kill count, totals) for the summary screen — a cohesive design pass rather than incremental styling.
