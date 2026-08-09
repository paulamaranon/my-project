# Quick Wins — The Last Village

Low-effort, high-visibility changes. Each is achievable in Canvas 2D / CSS with no new assets, no architecture changes, and roughly an hour or less of work per item. These are the fastest way to make the game look noticeably more finished.

## 1. Swap flat fills for radial gradients on every circular entity
Everywhere the code does `ctx.fillStyle = COLORS.x; ctx.fill();` on a circle (player, enemies, gold, core, forge, tower spots), replace the flat fill with a small radial gradient (light offset toward upper-left, darker toward the rim, using the same base hue). This alone gives every entity a sense of volume/roundness instead of looking like a flat sticker. No new colors need to be invented — just a lighter and darker variant of each existing `COLORS` value.

## 2. Add a simple drop shadow under every entity
Before drawing each circle, draw a soft dark ellipse (`ctx.ellipse` with low-opacity black fill, no stroke) slightly below and smaller than the entity. This single addition to `drawPlayer`, `drawEnemies`, `drawTowerSpots`, `drawCore`, `drawForge`, `drawGoldDrops` makes every object read as "standing on the ground" instead of floating on a flat plane — very cheap, very high perceived-quality payoff.

## 3. Load a real display font for the HUD and canvas labels
Add one Google Font (or any bundled web-safe alternative if the file must stay 100% offline — a system font stack like `"Segoe UI", "Trebuchet MS"` is already a step up from bare Arial) and apply it to `.hud-box`, `#centerMsg`, `#tooltip`, `#howto`, and the `ctx.font` calls in `drawCore`/`drawForge`/`drawTowerSpots`/`drawFloatTexts`. A single font swap changes the entire "professionalism" read of the UI in minutes.

## 4. Add small icons next to Gold, Weapon Level, and HP
Simple 16–20px glyphs (a coin circle for gold, a small sword/lightning bolt shape for weapon level, a heart or shield for HP) drawn as tiny inline Canvas/SVG shapes next to the existing text in `#hud`. Even hand-drawn geometric icons (a gold circle with a "$" or a two-triangle "sword") read far better than bare text labels.

## 5. Style the HUD panels with a border + subtle gradient/shadow
Update `.hud-box` CSS: add a 1–2px semi-transparent border (e.g. `border: 1px solid rgba(255,255,255,0.15)`), a subtle `box-shadow: 0 4px 12px rgba(0,0,0,0.4)`, and change the flat background to a subtle vertical gradient (`linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.25))`). This is a pure CSS change with no gameplay risk.

## 6. Give the health bars rounded corners + a border
Add `border-radius` and a 1px border to `#coreHpBarOuter` (already has radius — extend the same treatment to the canvas-drawn `drawHealthBar` bars by drawing a thin lighter-color outline rect around each). Small but makes every health bar look intentional rather than a raw two-rectangle debug draw.

## 7. Flash entities white on hit
In `updateBullets`, when a bullet hits an enemy, set a short `hitFlash` timer (e.g. `0.08s`) on that enemy; in `drawEnemies`, if `hitFlash > 0`, draw the circle in white/bright instead of its normal color for that frame. Cheap state addition, immediately makes shooting feel responsive.

## 8. Differentiate win/lose overlay colors
In `endGame(won)`, add a CSS class or inline style so `#centerMsg` gets a green-tinted border/glow for a win and a red-tinted border/glow for a loss (e.g. `border-top: 4px solid #4caf50` vs `#e04b3b` on the message panel, plus tinting the heading color). A two-line CSS/JS change that makes both end states feel distinct and intentional.

## 9. Style the "Play Again" button properly
Add a subtle gradient background, `box-shadow`, and a `:active` press-down state (`transform: translateY(1px)`) to the existing button CSS. Turns a flat default-looking button into something that feels clickable and designed.

## 10. Add a subtle vignette to the world background
In `drawGround`, after filling the flat color and grid, draw one large radial gradient overlay (transparent center, darker edges) across the visible canvas. Roughly 5 lines of Canvas code; immediately gives the play area a sense of atmosphere/depth instead of a flat uniform fill.
