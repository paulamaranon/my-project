# Visual Problems — The Last Village

Concrete, specific issues found in `index.html`, referenced by what actually renders. Ordered roughly by visual impact.

## 1. All entities are flat, unshaded circles/rectangles
`drawPlayer`, `drawEnemies`, `drawGoldDrops`, `drawTowerSpots`, `drawCore`, `drawForge` all use a single `ctx.fillStyle` solid color + thin stroke. There is no gradient, highlight, or shading anywhere in the render pipeline. This is the single strongest "cheap/prototype" signal in the project — nothing has volume or form, everything looks like a UI wireframe token rather than a game object.

## 2. No shadows — nothing appears to sit on the ground
No entity casts a shadow. Player, enemies, gold, towers, core, and forge all appear to float on top of the background rather than occupy the world. This flattens the whole scene into one visual plane.

## 3. Flat, empty background with no environment
`drawGround()` fills a solid color and draws a faint 80px grid at 4% opacity. There are no trees, paths, rocks, terrain variation, or town/wilderness boundary. The world reads as an empty test level, not a village under siege.

## 4. No hit, death, or impact feedback
Bullets colliding with enemies (`updateBullets`) only subtract HP silently — no flash, no particle, no knockback. Enemy death (`enemies.splice` in `updateEnemies`) is an instant disappearance with zero effect. Combat currently has no "juice" — the core action of the game (shooting things) doesn't feel impactful.

## 5. System-font UI reads as a debug overlay
Both the DOM HUD (`.hud-box`) and all canvas-drawn labels (`ctx.font = 'bold 12px Arial'` etc.) use default Arial/Helvetica. Combined with flat semi-transparent black panels and no icons, the HUD is functionally fine but visually indistinguishable from a placeholder debug UI.

## 6. No iconography anywhere
Gold, weapon level, HP, and every clickable world object (tower/core/forge) communicate purely through text labels (`"CORE"`, `"FORGE"`, `"+"`, `"Lv2"`, `"Gold: 30"`). There isn't a single icon, symbol, or pictogram in the entire game. This is a major contributor to the "unfinished" read since icons are one of the fastest, cheapest ways to signal production quality.

## 7. Enemies are visually undifferentiated beyond color/size
Fast and tank enemies are both plain circles distinguished only by radius and fill color (`#ff6b6b` vs `#8b2e2e`). There's no silhouette distinction (shape, spikes, posture) to make them read as different creature types at a glance, and neither enemy has a facing/movement indicator the way the player does (gun rectangle).

## 8. Health bars are minimal and undecorated
`drawHealthBar` draws a plain black background rect + solid color fill rect, no border, no rounded corners, no segment/notch styling. Functional but visually the lowest-effort possible treatment.

## 9. Tower range indicator looks like a debug circle
The translucent circle drawn behind built towers (`COLORS.towerRange`, 12% opacity) is a nice piece of information design but currently renders as a plain flat-opacity circle with a hard edge — reads as a leftover debug visualization rather than an intentional UI element.

## 10. End-game overlay has no ceremony
`#centerMsg` is a flat `rgba(0,0,0,0.75)` full-screen div with plain heading/paragraph text and a flat green button. Win and lose states look visually identical (only text differs) — there's no color/border/animation distinction between "you survived" and "the village fell," which undersells both the win moment and the loss moment.

## 11. Button and panel styling is default-CSS-level
The "Play Again" button and HUD panels have no gradient, border, inner/outer shadow, or hover/press animation beyond a flat background-color swap. This is the same "looks like a wireframe" issue as the canvas entities, just in the DOM layer.

## 12. No screen-level feedback for major events
Taking core damage, running low on core HP, or leveling up the weapon are all significant moments that currently produce only a small floating text number. There's no screen shake, no border pulse/vignette warning when the core is critical, no full-screen flash on level-up — moments that should feel weighty currently feel identical to routine background events.
