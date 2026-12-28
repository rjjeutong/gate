# Hold the Gate

A defence game (French title "Tenez la porte"). `index.html` plus the pictures in `img/`, no build step, no
dependencies. First version 2026-12-28. Robert asked for: enemies trying to reach a target
or hole, soldiers shooting them down, stronger weapons as the game advances, enemies that
get harder and some faster, and placing the army strategically. It is an original design in
the tower-defence genre: never copy the name, art or levels of an existing game.

- Live: https://pocketgamehouse.com/gate/ (GitHub Pages, repo `rjjeutong/gate`, branch `main`).
- Same family fonts as the card games (Titan One + Outfit), green field, orange and gold.

## What Robert asked for

First request: enemies heading for a target, soldiers shooting them, stronger weapons as the
game advances, tougher and faster enemies, strategic placement. While it was being built
(2026-12-28) he added: "make this game very interesting. need really nice graphics. make
multiple levels." Keep raising the art and variety; plain circles are not acceptable.

## Art (redone 2026-12-28)

Robert found the first version (round cartoon soldiers and blob raiders drawn in code) "too childish" and asked for
graphics good enough for adults, made with Higgsfield. He chose a realistic military look. So the game is no longer
one file: `img/` holds 21 WebP pictures (about 1 MB) generated on his Higgsfield account (model nano_banana_3, under
1 credit each) and cut out and sized here.

- Terrain, one per landscape, drawn under the road: `meadow`, `desert`, `snow`, `dusk` (810 x 1080).
- Soldiers `rifle`, `sniper`, `ice`, `gunner`, `bazooka` standing in `nest` (sandbags); raiders `walker` (foot soldier),
  `runner` (motorbike), `brute` (armoured car), `swarm` (drone), `pod` (truck that releases drones), `boss` (tank);
  scenery `tree`, `rock`, `pine`, `ruin`; the base `gate`.
- Moving sprites face right. `SPR` gives each its length in tiles, the point it turns around and where its muzzle is.
  `IMG` loads them; `sprite()` draws one; until a picture has loaded a plain shape is drawn instead.
- The road, wheel ruts, shadows, muzzle flashes, explosions and the flag are still drawn in code.
- To make a new sprite the same way: ask for a strict top-down view, subject facing the top of the image, on a flat
  pure magenta background; then key out the magenta, turn it to face right, trim and resize (the script used is not
  in the repo; it is a few lines of Python with Pillow and numpy). Spending Higgsfield credits needs Robert's yes.
- Screens use Oswald headings, dark panels and amber accents. No cartoon faces, no candy colours.

## How it works

- Everything is in tiles and seconds; the field is `COLS` x `ROWS` (9 x 12). The game is the
  object `G`. `step(dt)` advances it and has no screen code (it reports through `onEvent`);
  `draw()` paints the canvas over a background drawn once per level by `paintBg()` (ground,
  path, scenery, gate walls, on the off-screen canvas `bg`); `ui()` refreshes the HUD, shop
  and buttons only when something changed (`hudKey`). The shop buttons are built once
  (`buildShop`) and only their classes and text change, so a tap is never lost to a rebuild.
- `LEVELS`: eight levels, each with a field (`MAPS`, a list of corner points), a landscape
  (`THEMES`: meadow, desert, snow, dusk), `w0` (where on the difficulty curve it starts),
  the number of waves and the starting coins. `W()` = `w0` + wave is used for raider hit
  points, speed, wave make-up and unlocks. A level is won when its last wave is cleared
  (that wave always has a boss); stars: 3 with 18+ lives, 2 with 10+, else 1. Level n opens
  when level n-1 has a star. `startLevel(-1)` is the endless game (best wave kept).
- Seven tiles per field hold scenery (`G.deco`, `G.block`) and cannot be built on.
- `TOW`: rifle, sniper (instant, pierces armour), freezer (slows a group), gunner, bazooka
  (blast); `unlock` is on the `W()` scale (1, 3, 5, 7, 10). Three levels each: `stat(t)`,
  `upCost(t)`, `sellFor(t)` (60% of what was spent).
- `POW`: bomb (tap the button, then the field; 30 s recharge) and freeze (slows every
  raider; 45 s), unlocked at `W()` 2 and 4. Recharge only runs during a wave.
- `FOE`: walker, runner (fast), brute (slow, armoured), swarm (packs of three), pod (splits
  into two swarm on death, via `G.born`), boss (costs 5 lives). `makeWave(w,last)`.
  Hit points grow 17% a wave, speed up to +50%.
- 20 lives. A wave cleared pays 20 + 3 x W and the next starts by itself after 5 seconds.
- Touch: pick a soldier in the shop row and tap the field (it stays picked); tap a soldier
  for its range and Upgrade / Sell. x2 speed. The game stands still while a box is open or
  the page is hidden. Nothing is saved mid-game. Keys: `gate-stars`, `gate-best`,
  `gate-sound`, `pgh-lang`.
- Sound: a few synthesised blips (`beep`), off until switched on in Settings.
- Text in `STR` (English and French) via `L()`; accents as `\u` escapes; straight quotes only.
- Counters: `pghCount('gate', ...)`: `start` at wave 1, `cleared` on a level won, `over` when the gate falls.
- `window.__gate` exposes the game for tests (`paused`, `startLevel`, `step`, `place`...).

## Tested (2026-12-28, headless Chrome only)

A bot that builds a mixed army and uses both powers won levels 1 to 7 (mostly 3 stars) and
lost level 8 on wave 11 of 12 with coins unspent (it never builds more than 17 soldiers);
a bot that only buys rifles wins level 1 and loses from level 2. Endless: about wave 25.
Real taps on the field, shop, bomb, freeze, level buttons, Next level, and the French
screen were checked, and each landscape was looked at in a screenshot. Not tested: a real
phone, sound, and whether the difficulty feels right to a person; the numbers are first guesses.

## Next ideas (not asked for)

More levels and landscapes, a save for the game in progress, more raider kinds, richer soldier art and animation, music.
