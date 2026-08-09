# Visual Summary — The Last Village

Audit date: 2026-08-09
Source reviewed: `index.html` (single-file HTML5 Canvas game)

## 1. Overall visual impression

**Yes, it currently reads as a placeholder / prototype, not a finished game.** This is expected and normal for an MVP built to validate the gameplay loop — but it is visually a first draft. Every entity in the game is a flat colored circle or rectangle drawn with raw `ctx.arc()` / `ctx.fillRect()` calls, on a plain solid-color background with a faint grid. There is no shading, no texture, no outline treatment beyond a single flat stroke, and no particle or animation feedback beyond floating damage/gold numbers.

**What makes it feel low-end, specifically:**
- Every character/enemy/structure is an unshaded flat-color circle (player, fast enemy, tank enemy, gold pickup are all just different-colored dots of different sizes).
- The background is a single flat fill color (`#2b3a26`) with a 1px, 4%-opacity grid — there is no sense of terrain, town layout, paths, or environment.
- The town core, forge, and tower spots are undecorated circles with a text label drawn on top (`"CORE"`, `"FORGE"`, `"+"`, `"Lv2"`) in plain Arial — this is a wireframe/blockout look, not art.
- UI panels are semi-transparent black boxes with default system-font (Arial) text — functional but generic, indistinguishable from a debug overlay.
- No lighting, no shadows under any entity, no glow on projectiles or gold, no screen feedback (hit flash, shake, impact burst) when something takes damage or dies.
- Bullets are small flat dots; there's no muzzle flash, trail, or impact effect.

**What already looks good / is a solid foundation:**
- The color palette is already coherent and not random: cool blue player vs. warm red/brown enemies vs. gold/amber economy elements vs. earthy green environment. This is a real palette, not default red/green/blue debug colors — it just isn't rendered with any depth.
- The HUD layout (top-left resources, top-center timer/HP, bottom-center help text) is a sensible, uncluttered structure that most polish work can build on directly without rearranging.
- Core interaction feedback exists functionally (tooltips on hover, floating +gold/-HP text, flash message for invalid actions, HP bar color-shifts red as it drops) — the *information* is right, it just needs a visual upgrade pass, not a redesign.
- Tower range indicator (soft translucent circle) is a nice touch already in place — it just needs to look intentional rather than like a debug circle.

**What should be improved first:** see [visual_priority_plan.md](visual_priority_plan.md) — in short, entity rendering (radial-gradient shading on all circles + drop shadows), then the ground/environment layer, then UI panel styling, then hit/death/upgrade juice effects.

## 2. Art style

There is currently **no defined art style** — the visuals are geometric placeholders (circles, rectangles, straight lines), not an art direction. That's fine at this stage; the palette does hint at a direction.

- Nothing is mismatched in the sense of clashing styles, because nothing has a style yet — everything is the same flat-shape treatment, so at least it's *consistent* in its rawness.
- Nothing is blurry or stretched (canvas vector shapes render crisply at any resolution), which is a genuine advantage to build on.
- Everything is "too simple" by design — single-color circles with no shading, no silhouette variation between enemy types beyond radius and color, no directional facing indicator on enemies (the player has a gun rectangle showing aim direction; enemies do not).

**Recommended style direction:** a **stylized top-down "cozy-but-threatened" village look** — soft radial-gradient shading on all circular units (light-source-from-above look), warm torch-lit town core, painterly/textured ground instead of flat fill, silhouette-based enemy shapes (small triangle/blob for fast enemy, hulking rounded-square for tank) rather than pure circles-of-different-sizes. This direction is achievable entirely in Canvas 2D (gradients, shadows, simple procedural shapes) without needing external art/sprite assets, which matters since this is a single-file, zero-dependency project.

## 3. Color and lighting

- **Palette:** Coherent and reasonably attractive already (see summary above). No changes needed to the hues themselves for an MVP-to-polished jump.
- **Contrast:** Adequate but flat. Player (`#5ec1ff` light blue) and tank enemy (`#8b2e2e` dark red) both read fine against the green background; the fast enemy (`#ff6b6b`) and gold (`#ffd447`) are the two elements designed to draw the eye and currently do stand out — this part is working.
- **Lighting:** None. Every shape is a single flat fill color with a thin stroke outline. There is no light source, no shadow cast on the ground, no highlight/shading on any entity. This is the single biggest reason everything reads as "cheap" — flat-fill circles are the visual signature of a wireframe prototype.
- **Depth separation:** Currently entities are separated from the background only by color contrast and a thin dark stroke (`ctx.strokeStyle`). There is no drop shadow anywhere, so nothing appears to sit "on" the ground — everything looks like it's floating/pasted onto a flat plane.

**Needed:** radial gradients on all entity fills (simulate a light source), soft drop shadows (simple offset dark ellipse under each circle, cheap to render) under player/enemies/towers/core/forge, and a subtle vignette or glow around high-value elements (gold, core, forge) to direct attention. These are all inexpensive Canvas 2D operations — no asset pipeline required.

## 4. UI quality

- **Panels:** `rgba(0,0,0,0.35)` boxes with `border-radius: 8px` — functional, flat, no border/glow, no depth (no box-shadow). Reads as a debug overlay, not a game HUD.
- **Fonts:** Default `Arial, Helvetica, sans-serif` throughout, both in the DOM HUD and inside canvas-drawn labels (`ctx.font = 'bold 12px Arial'`). System-font UI is one of the fastest visual "tells" of an unpolished/prototype project. No custom or game-appropriate typeface is loaded.
- **Spacing/layout:** Actually fine — the HUD is not cluttered, elements don't overlap, padding is present and consistent. This does not need restructuring, only restyling.
- **Icons:** None exist. Gold, weapon level, and HP are all shown as plain text/bars with no iconography (no coin icon, no sword/weapon icon, no heart or shield icon). Adding small iconography next to each stat is one of the highest-leverage, lowest-effort UI upgrades available.
- **Buttons:** The single "Play Again" button (`#4caf50` flat green, flat hover-lighten) is plain CSS with no border, shadow, gradient, or press-state — reads as a default Bootstrap-less HTML button.
- **End-game overlay:** Plain black-transparent full-screen div with a heading and paragraph — functional but has zero ceremony (no animation on appearance, no colored border framing win vs. loss differently, no icon/banner).

**Verdict:** UI is *structurally* sound (good layout decisions) but *stylistically* is default/system — this is the second-highest leverage area after entity rendering, because a game-appropriate font + panel styling (gradient/border/shadow) + a handful of small icons will visibly transform the "professionalism" read in about an hour of work.

## 5. Animation and visual feedback

This is currently the thinnest part of the project. What exists:
- Floating text on gold pickup, core repair, weapon upgrade, tower build/upgrade, and core damage (`addFloatText`) — text rises and fades. This is good bones for "juice" but it's the *only* feedback currently in the game.
- A CSS `transition` on the core HP bar width (0.15s) and a `flashMessage` fade for invalid-action feedback.

What's missing entirely:
- **No hit feedback** — enemies don't flash, shake, or react visually when a bullet lands; they only shrink their (already tiny) health bar.
- **No death effect** — enemies simply vanish (`enemies.splice`) the instant HP hits 0. No particle burst, no fade-out, no scale-down.
- **No muzzle flash / shot feedback** from the player or towers beyond the bullet itself appearing.
- **No impact/gold-collect particle burst** — gold coins just disappear silently into the gold counter.
- **No build/upgrade ceremony** — a tower being built or upgraded only shows floating text; there's no radial pulse, flash, or scale pop on the structure itself.
- **No screen shake or hit-stop** on core damage, which is the moment that most needs to feel weighty since it's tied to the lose condition.
- **No player damage feedback visual** (note: player doesn't currently take damage in this MVP loop directly from enemies, but any future feedback moments — level-ups, near-death core state — have no pulsing/warning treatment; e.g., the core doesn't visually alarm when critically low beyond the bar turning red).

**Verdict:** this is the area with the best effort-to-perceived-quality ratio. Simple particle bursts, hit-flashes (redraw the entity white for 1 frame), and a scale/squash pop on death or build/upgrade are all cheap Canvas operations that dramatically increase the "satisfying" feel without needing new art or engine changes.

## 6. Backgrounds and environment

- The world is a flat single-color fill (`#2b3a26`) with a barely-visible 4%-white grid every 80px. It does not read as a "town" or "field" — it reads as an empty test arena.
- There is no visual distinction between "inside the town" and "outside the town" (where enemies come from) — the design doc calls for enemies to come from outside the town, but visually there is no town boundary, wall, path, or edge-of-map treatment to sell that framing.
- No decorative elements at all: no trees, rocks, dirt paths connecting the core/forge/towers, no fences, no terrain variation, no cast shadows.
- The three tower spots, core, and forge sit in open space with nothing connecting them visually as "a town" — currently they read as isolated debug markers on a green field.

**Biggest single background win:** a simple procedural ground pass — scattered static decoration (a fixed seed of trees/rocks/bushes placed once at load, drawn behind entities), a lighter dirt-path texture connecting the core to the tower spots/forge, and a subtle radial darkening/vignette toward the map edges to reinforce "this is the wilderness where enemies come from" vs. "this is the safe town center." None of this requires external art assets — procedural circles/polygons in a few earth tones will read as "environment" instead of "flat fill."

## Bottom line

The gameplay loop and code structure are solid; the *entire* visual layer is currently wireframe/placeholder by design (appropriate for an MVP). Every recommendation in this audit is achievable in-canvas with gradients, shadows, procedural decoration, and small transition/particle effects — **no external art assets, sprite sheets, or engine change is required** to take this from "prototype" to "polished indie game" look. See [visual_problems.md](visual_problems.md), [quick_wins.md](quick_wins.md), [high_impact_upgrades.md](high_impact_upgrades.md), and [visual_priority_plan.md](visual_priority_plan.md) for the actionable breakdown.
