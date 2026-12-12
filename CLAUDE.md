# Tower Defense — Project Context

Vanilla JS tower defense game. No frameworks, no build step, no package manager.
All code is plain JS loaded via classic `<script>` tags in `index.html`, sharing globals.

The game area is a 3D scene rendered with **Three.js r128**, vendored at
`vendor/three.min.js` so the game works offline. Use r128 (or anything before r160):
later releases dropped the UMD build, and ES modules don't load over `file://`.
The sidebar, menus and overlays are still drawn on a 2D canvas on top.

The last 2D-only version is commit `7907820` (the `main` branch when the 3D work began).

## Running / Previewing

**Browser:** open `index.html` directly — works fine over `file://`, no network needed.

**Preview tool:** the sandbox cannot `open()` files from the project directory directly
(PermissionError even though `os.path.exists()` returns True). Workflow every session:

```bash
# 1. Sync files to /tmp where the sandbox CAN read them (re-run after every edit)
rsync -a --delete --exclude .git "/Users/dj/Documents/Code/Tower Defense Claude/" /tmp/td-game/

# 2. Start preview server (launch.json already configured)
# preview_start("tower-defense")  →  port 3333
```

`dev/serve.py` is the local HTTP server (gitignored). `/tmp/td-serve.py` is what the
preview tool actually executes — it serves from `/tmp/td-game`.

**Stale JS in preview:** the browser caches scripts. After syncing, run
`await fetch('/game.js', {cache:'reload'})` (for each changed file) and then
`location.reload()`. Console messages also survive reloads, so an old error can look new.

**rAF pauses** while the preview tab is hidden or during an eval call. To advance the game
from eval, drive the loop by hand:

```js
window.step = n => { for (let i = 0; i < n; i++) { update(1/60); draw(1/60); } };
startWave(); step(600);   // 10 s of game time
```

Keep eval snippets short: long ones fail with "Internal error".

**Clicking in preview:** the canvas backing store is scaled by devicePixelRatio, so
`canvas.width` is *not* the logical width. Convert logical game coords with
`CANVAS_W`/`CANVAS_H`:

```js
const r  = canvas.getBoundingClientRect();
clientX  = r.left + gameX * (r.width  / CANVAS_W);
clientY  = r.top  + gameY * (r.height / CANVAS_H);
```

That works for the sidebar and menus. Map tiles are picked by raycasting into the 3D scene,
so a tile's screen position depends on the camera. Get it with
`Render3D.project(pixelX, pixelY, 0.18)` (tile centre, grass height; returns logical px),
then convert as above — after the camera has finished easing in (≈1 s after leaving the
menu). Or skip the mouse: set `state.selectedTowerType` and call `placeTower(col, row)`.

## Canvas / Layout Constants

Defined in `map.js` (loaded first):

```
TILE_SIZE = 64       (baseline: 48px — scale factor _TS = TILE_SIZE/48 in towers.js)
COLS      = 20
ROWS      = 14
UI_WIDTH  = 200
CANVAS_W  = 1480     (COLS*TILE_SIZE + UI_WIDTH)
CANVAS_H  = 896      (ROWS*TILE_SIZE)
```

UI panel starts at `UI_X = COLS * TILE_SIZE = 1280`.

These are *logical* sizes. `fitCanvas()` (game.js) scales both canvases to fill the window
and sizes their backing stores at up to 2× devicePixelRatio (it also reruns when the
pixel ratio changes); `draw()` applies `ctx.setTransform(renderScale, …)` so all 2D code
keeps using logical coordinates. The WebGL buffer is further capped at ~4M pixels
(`MAX_PIXELS` in render3d.js) so big HiDPI screens stay fast.

Two stacked canvases:
- `#scene3d` — WebGL, covers only the game area (logical 0–1280 × 0–896)
- `#gameCanvas` — 2D, full width, `z-index: 1`. Cleared to transparent each frame; draws
  the sidebar, overlays, HP bars and damage numbers. Receives all input.

UI layout (from `ui.js`):
```
STATS_Y      = 10
TOWER_BTNS_Y = 128   (7 buttons × TOWER_BTN_H(38) = 266px)
TOWER_INFO_Y = 402   (TOWER_BTNS_Y + 7*38 + 8)
CONTROLS_Y   = CANVAS_H - 142
```

## Script Load Order

```
audio.js → particles.js → map.js → enemies.js → towers.js → waves.js
  → vendor/three.min.js → vendor/CopyShader.js → vendor/LuminosityHighPassShader.js
  → vendor/EffectComposer.js → vendor/UnrealBloomPass.js → render3d.js → ui.js → game.js
```

The four vendor files after three.min.js are the r128 `examples/js` versions, for bloom.
EffectComposer.js is only there for `THREE.Pass` / `THREE.FullScreenQuad`.

Each file can reference globals defined in earlier files (functions in later files are
fine to call at runtime, e.g. render3d.js uses `roundRect` from ui.js inside draw calls).
`_TS` (tower scale) is in towers.js. `_ES` (enemy scale) is in enemies.js.

## Game State

All runtime state lives in one object created by `makeState(mapIndex)` in `game.js`.
Key fields:

```js
state.phase             // 'menu' | 'build' | 'countdown' | 'fight' | 'gameover' | 'victory'
state.waveIndex         // 0-based, increments after each wave completes
state.endlessMode       // bool — waves beyond index 20 use generateEndlessWave()
state.towers[]          // Tower instances
state.enemies[]         // Enemy instances (alive only)
state.projectiles[]
state.particles[]       // Particle instances — victory confetti only
state.floatingTexts[]   // FloatingText instances (damage numbers)
state.spawnQueue[]      // [{type, delay}] for current wave
state.selectedTower     // Tower | null
state.selectedTowerType // string | null (build mode)
state.mouseCol/mouseRow // tile under the pointer (raycast, re-picked every frame), -1 when none
state.countdown         // seconds remaining in countdown phase
state.waveModifier      // 'Armored' | 'Haste' | 'Swarm' | null
state.paused, state.speed
state.shake             // {x, y, timer, duration, intensity} — camera shake, game pixels
state.flashTimer        // boss-death white flash
```

Game logic works in 2D pixel coordinates (x, y on the 1280×896 map). Only render3d.js
knows about 3D.

## Tower System

Defined in `TOWER_DEFS` (towers.js). All 7 types:

| Key    | Cost | Damage | Rate  | Range | Special |
|--------|------|--------|-------|-------|---------|
| Basic  | 50   | 25     | 1.0/s | 2.2   | —       |
| Sniper | 100  | 85     | 0.5/s | 4.0   | —       |
| Cannon | 125  | 50     | 0.75/s| 2.5   | AOE 1.1 tiles |
| Freeze | 75   | 5      | 1.5/s | 2.0   | 50% slow |
| Rapid  | 80   | 8      | 4.0/s | 1.5   | —       |
| Laser  | 110  | 30     | beam  | 3.0   | Continuous piercing beam |
| Tesla  | 100  | 40     | 0.8/s | 2.5   | Chain lightning (3 hops) |

Range is stored in tile units in TOWER_DEFS; `tower.range` getter multiplies by TILE_SIZE.
Upgrades: level 1→2 costs `cost*0.5`, level 2→3 costs `cost`. Max level 3.
Sell value = `invested * 0.6`.
`canPlaceTower(col, row, type)` (game.js) is the single placement rule, used by
`placeTower()` and by the 3D placement preview.

towers.js holds only data and logic (`Tower`, `Projectile`, `FloatingText`); all tower
visuals are in render3d.js.

**Laser** fires a continuous beam every frame (no projectile). Uses dot/cross product to
test each enemy against the beam line. `tower.beamActive` drives the 3D beam; game.js
clears it on game over, since towers stop updating then.

**Projectiles** fly to their target's last known position (`p.tx`/`p.ty`), so a Cannon
shell whose target dies first still lands where it was aimed.

**Tesla** fires a burst then chains to up to 3 nearby enemies within `1.5*TILE_SIZE`.
`TESLA_CHAIN_MULTS = [0.6, 0.35, 0.2]` — damage decay per hop.
`tower.chainPoints` stores the bolt path; `tower.chainTimer` drives the visual fade (0.18s).

**Visual timers** (`flashTimer`, `recoilAnim`, `chainTimer`, `placementAnim`) are ticked
only by `Tower.tickVisuals(dt, rawDt)`, which game.js calls every frame in every phase —
`Tower.update` only runs during fights, so ticking them there left effects frozen on
screen between waves. render3d.js reads them:
- `recoilAnim = 0.12` on fire — the model's recoil group slides back by
  `(recoilAnim/0.12) * recoilDist` (per-type distance in render3d's `BUILD` table).
- `placementAnim = 0.38` on placement — scale bounce 0 → 1.25 → 1. Uses real time, so a
  tower placed while paused still appears.

**Per-tower stats:** `tower.totalDamage` and `tower.killCount`.
Kill credit: `e.lastHitTower` is set on every hit; checked when enemy dies.

## Enemy System

`ENEMY_DEFS` in enemies.js. Types: Scout, Soldier, Tank, Speeder, Healer, Boss.
`_ES = TILE_SIZE / 48` scales radii (used for hit tests).

Movement: enemies follow `PATH_WAYPOINTS[]` (pixel coords derived from map waypoints).
`e.progress` = waypoint index reached (used for tower targeting priority).
`e.escaped = true` when reaching the last waypoint → player loses a life.
`e.displayHp` eases toward `e.hp` for the HP bars. It must start at the adjusted HP after
spawn modifiers (game.js sets `e.displayHp = e.hp`), otherwise it exceeds `maxHp`.

Wave modifiers applied at spawn:
- `Haste`: `speed *= 1.4`
- `Armored`: `e.waveArmored = true` (50% damage reduction in `takeDamage`)
- `Swarm`: `hp *= 0.5`, but double count spawned

Endless HP scaling: `scale = 1 + tier * ENDLESS_HP_SCALE` where `ENDLESS_HP_SCALE = 0.12`.

## Maps

`MAP_CONFIGS` in map.js: 12 maps, each `{ name, theme, difficulty, diffColor, desc, waypoints }`.
The difficulty label is display-only. Everything else (path tiles, 3D island, road,
scenery, portal, castle, menu thumbnail) is derived from the waypoints.

`theme` picks a look from `THEMES` (map.js): `meadow`, `autumn`, `desert`, `snow`,
`volcanic`. A theme holds palettes for the grass, road, cliff sides and scenery (plus tree
density and conifer share), the sky gradient and fog, light colours, the ambient particle
mode (`firefly` / `leaf` / `dust` / `snow` / `ember`) and the menu thumbnail colours.
Themes other than meadow are written as overrides of `MEADOW` via `withMeadow()`, so a new
theme only lists what differs. A `road.glow` colour adds glowing cracks (emissive map). `grass.flowerCentre: false`
(autumn) drops the flowers' yellow centres, for themes whose 'flowers' are fallen leaves.
render3d.js reads the theme in `applyTheme()` when a map is built (`TH`); `mapTheme(i)`
returns it. Rules for new maps:
- Waypoints are tile coords (`col` 0–19, `row` 0–13); consecutive waypoints must share a
  row or a column (straight segments only).
- The first waypoint must be on a board edge with the first segment pointing away from
  that edge, and the last must be on an edge with the last segment pointing toward it.
  The portal and castle go in the border ring, one tile beyond the path's ends.
- Keep a grass row/column between parallel segments, or they merge into a 2-wide road.
  Crossings are fine (Spiral, Crossroads).
- Append new maps at the end: saves store `mapIndex`, so reordering breaks them.
- Entrances and exits can be on any edge. The default camera is set back far enough that
  a portal or castle at the island's front corners stays in view, and the portal and castle
  fade (`applyFade` in render3d.js) when they stand between the camera and the board, e.g.
  an exit on the front edge, so the tiles behind them stay visible.

## Waves

`WAVES` array: 20 hand-crafted waves. Beyond that, `generateEndlessWave(waveIndex)`
produces procedural waves in 5 rotating patterns (0=boss assault, 1=speeder swarm,
2=tank wall, 3=soldier horde, 4=mixed).

`waveIncome(waveIndex)` = `25 + waveIndex * 3` gold on wave clear (0-based index).
`waveCleared()` (game.js) does the between-waves bookkeeping: income, life regen, countdown,
auto-save and banner. The Victory screen's **Continue in Endless** button calls
`continueEndless()`, which switches the run to endless mode and runs `waveCleared()` for
wave 20, since the victory branch skips it.
Early send bonus: `Math.floor(state.countdown * 5)` gold.

## 3D Renderer (render3d.js)

`Render3D` is an IIFE. If `THREE` is missing or WebGL fails it returns a no-op stub with
`ok: false`, and `draw()` shows an error message in the game area instead of crashing.

It only **reads** game state. Each frame `Render3D.render(state, rawDt)`:
1. Rebuilds the map (ground, road, scenery, portal, gatehouse) when
   `PATH_WAYPOINTS_TILES` changes identity, i.e. after `setMap()`.
2. Syncs towers / enemies / projectiles into view Maps keyed by the game object: a view is
   built the first time an object appears and disposed when it's gone. A tower's model is
   rebuilt when its level changes.
3. Updates the placement ghost and range rings, laser/lightning ribbons, particle pools,
   portal and camera, then renders.

**World coordinates:** one tile = one unit; game pixel (x, y) → world
(`x/TILE_SIZE - COLS/2`, height, `y/TILE_SIZE - ROWS/2`), +Y up. Road at y 0, grass at
`GRASS_Y = 0.18`, island bottom at -1.6, with a one-tile border ring around the board.

**Assets:** none. Textures (grass, road, cliffs, portal swirl, glows) are painted on
canvases, in the current map's theme colours (rebuilt with the map); models are low-poly Phong primitives built in code (`BUILD` table for
towers, `buildEnemy`). Reused geometries/materials go through `G(key, fn)` / the `SHARED`
set, which `disposeTree()` skips.

**Event hooks** called from game.js: `onSpawn(e)`, `onDeath(e)`, `onEscape(e)`,
`onExplosion(x, y)` (Cannon AOE), `onPlace(t)`, `onUpgrade(t)`, `onSell(t)`. Add new
effects here rather than in game logic. Effect pools: `sparks` (Points), `debris`
(InstancedMesh), `smoke` / `flashes` / `rings` / `decals` (sprite pools), and `ambient`
(the theme's fireflies, leaves, dust, snow or embers).

**Shot and hit effects** need no game hooks; they read two facts the game records.
Each tower counts its shots in `t.shots` (Tesla and projectile towers; Laser has its beam).
`syncTowers` calls `onFire(t, v, state)` when the count goes up. A view rebuilt on
upgrade starts from the current count, so it can't replay a shot. That gives:
- a star muzzle flash (`STAR`) with random rotation;
- Cannon and Sniper muzzle smoke;
- Basic and Rapid brass casings;
- the Freeze frost ring;
- Tesla `zap` on the enemies the bolt reached (jitter, flicker, sparks).

A projectile sets `p.hit` when it reaches its target, rather than stopping because the
target died first. When its view is removed, `syncProjectiles` calls `bulletHit()` for hits
by Basic, Rapid and Sniper.
`shatter()` always runs for Freeze. Sniper rounds draw a tracer `Ribbon` from the muzzle,
which fades over 0.2s (`fadingTrails`). `onExplosion` adds a rolling dust ring (smoke puffs
take `vx`/`vz`), dirt that lies for about 2s, and a longer scorch. It sets `hop` on enemy
views in the blast. Laser beams leave `burns` that cool from orange to scorch.

**New game state:** when `render()` gets a different `state` object (new game, quit to
menu, loaded save), `clearEffects()` empties every effect pool and the Sniper tracers, and
ends the Boss close-up. It removes the old projectiles without impact effects, so nothing
carries over onto the next map. A new pool needs a `clear()` and a place in that list.

**Deaths:** a shared burst plus per-type extras in `onDeath`:
- Tank: a burning wreck from the `wrecks` pool, about 3s;
- Healer: a green flash and a ring out to its aura (`ENEMY_DEFS.Healer.healRadius`, in tiles,
  shared with the healing code and the aura model);
- Speeder: wreckage thrown forward along `moveAngle`;
- Soldier: its helmet flies off.

**Boss entrance** (`onSpawn` → `bossEntrance`): a portal surge, a rumble and a ~1.6s
camera close-up on the portal (`bossCam`, restored by `endBossCam`). `orbit`, `zoomBy` and
`resetCamera` end it early. The camera move and rumble are skipped under
`prefers-reduced-motion`.

**Day/night:** `applyLight(k)` darkens the theme's lights, fog and sky toward night (k 0→1,
with a translucent clear colour over the CSS sky), and lights the castle windows. The menu
cycles k once a minute (`menuClock`); everywhere else k = 0. Note that `render()` treats `state.speed` 0 as 1, so
use `state.paused` to freeze effects for a screenshot.

**Bloom:** only emitted light glows. `bloom.prepare()` runs before the normal render:
- It draws the scene into a half-size target, with every lit material swapped for a basic
  material of its emissive colour (and `emissiveMap`).
- Additive materials, opaque unlit ones and any with `userData.glow` are drawn as they are.
- Other transparent sprites, points and meshes (smoke, decals, range rings) are hidden.
- `UnrealBloomPass` then blurs that target.

`bloom.composite()` adds the blur onto the canvas. It adds colour without touching alpha, so
glows light up the CSS sky too. To make something glow, give it an emissive colour or an
additive material. Its brightness then decides how much it blooms (threshold 0.1).

`B` toggles bloom (`Render3D.toggleBloom()`). The setting is saved in `localStorage('td_bloom')`.
Without the vendor files, bloom is simply off.

**Lights:** two `PointLight`s, `portalLight` and `gateLight`, are placed when the map is
built. Keep the light count fixed, since changing it recompiles every shader. Tesla, Freeze
and Laser have an additive light pool on the grass (`v.pool`):
- it brightens at night and when the tower fires;
- it is dimmed on pale themes (`poolDim`, from `TH.grass.base`);
- it is skipped by `pickTile` via `userData.noPick`.

Shadows use `PCFShadowMap` with `shadow.radius`; PCFSoft ignores the radius.

**Tower tiers** (`buildTowerModel`, shared by all types):
- level 2 adds buttresses;
- level 3 adds a pulsing emissive core ring (`v.core`) and three orbiting rune stones
  (`v.runes`).

Per-type extras in `BUILD`:
- Basic: shields at L2, a muzzle brake at L3;
- Cannon: an armour skirt from L2;
- Sniper: an antenna at L3;
- Tesla: a halo (`v.halo`) at L3.

**Sidebar icons:** `towerIcon(type, grey)` renders a level-1 model once into a 64px canvas,
in its own small scene at 4× size, then scales it down. The grey copy is for unaffordable
towers. The stub returns null, and ui.js then draws the old colour swatch.

**Enemy animation** (`ANIM`):
- Scout: squash and stretch;
- Soldier: swings its arms against its legs;
- Tank: scrolls its treads (its own clone of `TREAD`) and sweeps its turret;
- Speeder: banks on `v.turn`, the heading still to swing, set in `syncEnemies`;
- Boss: 1.2× scale, glowing `crackLines`, and feet that stomp. A landing calls `stomp()`,
  which makes a dust puff and a small `rumble` (skipped under reduced motion).

Once the game is over (game over or victory) the remaining enemies' animations freeze, so
they don't walk in place or stomp under the end screen.

**Freeze visuals:** the crystal pulses on each shot, and the shard tumbles and trails frost
mist. Slowed enemies get a frost patch (`FROST` texture, fades with the last 0.4s
of `slowTimer`), a blue tint and falling snowflakes. Each enemy view has its own
animation clock (`animT`) advanced by `dt * slowFactor`, so slowed enemies walk slowly.

**Input:** `pickTile(clientX, clientY)` raycasts the grass, road and tower models (ignoring
glow sprites, which Three.js would hit even where transparent) and returns `{col, row}` or
null. game.js wraps it in `tileAt()`, which returns null over the sidebar or the menu.
`updateHoverTile()` re-picks the hovered tile from the last pointer position every frame,
since the camera can move while the pointer doesn't. `handleClick(mx, my, tile)` gets both
the logical point (for UI) and the picked tile (for the map).

**Overlay:** `drawOverlay(ctx, state)` draws enemy HP bars (only once damaged; the boss
always) and floating damage numbers on the 2D canvas at `project(x, y, h)` positions.

**Camera:** eases `cam` toward `goal` (target, radius, azimuth `th`, polar `ph`).
`HOME` is the default framing; the game area's aspect ratio is fixed (letterboxed), so it
fits every window. Right-drag → `orbit()`, wheel → `zoom()` (radius 9–40, wheel deltas
normalized to pixels), `C` → `resetCamera()`. The menu shows a slow turntable (disabled
under `prefers-reduced-motion`). `state.shake` offsets the camera.

## 2D Overlay / UI Rendering

All drawn with `ctx.save/restore` on `#gameCanvas`. No DOM UI.

`drawUI()` → `drawStats()` + `drawTowerButtons()` + `drawTowerInfo()` + `drawControls()`

Draw order in `draw()`: 3D render → clear 2D → menu (returns early) → HP bars / damage
numbers → flash → danger border → countdown → sidebar → boss HP bar → wave banner →
pause → game over / victory (+ confetti) → sound panel → hotkeys → FPS.

Click detection mirrors drawing coordinates exactly (same constants, same math).
`handleClick()` (menu branch at the top, then the map), `handleSidebarClick()`,
`handleTowerActionClick()` in game.js.
`canvasXY(clientX, clientY)` converts browser coords → logical coords via `getBoundingClientRect`.

**Input is Pointer Events** (mouse, touch and pen through one path; no mouse/touch/click
listeners). `pointerdown`/`move`/`up`/`cancel` are on window, so a finger that lands on the
letterbox still counts; presses that start on the canvas are captured. One `press` tracks a
gesture from first pointer down to last up; `fingers` holds every pointer currently down.
- A primary press (left click, tap) calls `handleClick` on release if it moved less than
  `SLOP` (mouse 4px, touch/pen 10px) and no second finger joined. Touch resolves at the
  point it landed (where the preview was shown); mouse at the release point.
- Right-drag (mouse) or one-finger drag (touch/pen) on the map → `Render3D.orbit()`; two
  fingers → pinch, `Render3D.zoomBy(oldSpread / newSpread)`. Left-drag with a mouse does
  nothing.
- A right-click without dragging cancels placement/selection. On a Mac, Ctrl-click fires
  `contextmenu` mid-press, which marks the mouse press as secondary. A touch long-press
  also fires it and must stay a normal press.
- `Audio.init()` runs on pointerup, which phones accept as a user gesture for audio.
- Hover (mouse/pen only) is a separate canvas `pointermove`: sets `pointer`, menu hover and
  the cursor. A resting finger sets `pointer` too, so the placement preview shows under it.
- `touch-action: none` on body stops the browser's own pan/zoom.
- For testing, dispatch `new PointerEvent(type, { pointerId, pointerType, clientX, clientY,
  button, buttons, bubbles: true, cancelable: true })` at the canvas (or `document.body` for
  the letterbox).

Menu layout lives in ui.js and is shared by drawing, hover and clicks: map cards
(`MENU_CARDS`: `perRow=6`, `w=210`, `h=172`, `gapX=18`, `gapY=14`, `y=164`; `menuCardPos(i)`,
`menuCardAt()`, `menuCardsBottom()` = top of the resume button / leaderboard), difficulty
buttons (`MENU_DIFFS`, `MENU_DIFF_BTN`, `menuDiffX(i)`) and the Endless toggle
(`MENU_ENDLESS_BTN`). `menuHitAt(mx, my)` returns what's under a point
(`resume`/`difficulty`/`endless`/`map`) and drives both clicks and the cursor. 12 maps fill
two rows; a 13th starts a third row, which pushes the leaderboard near the bottom edge.
Minimaps are painted once per map into an offscreen canvas (`miniMapCache` in map.js) and
reused every frame.

The selected-tower panel layout is `TOWER_INFO` (ui.js): height 276, a fixed 4-line hint
slot at +83, priority buttons at +145 (rows 26 apart), upgrade at +199, sell at +234.
`drawTowerInfo` and `handleTowerActionClick` both read it, so they can't drift apart.
Hints wrap by measured width. Two-click sell confirmation with 2.5s timeout. Tower buttons
show the tower's 3D icon (`Render3D.towerIcon`) and their stats right-aligned inside the
button, on the name and cost rows.

`particles.js` now only holds `Particle`, `rand()` and `spawnVictoryParticles()` (110
confetti pieces, drawn after `drawVictory()` so they appear on top of the overlay).
`rand()` is also used by render3d.js.

## Visual Effects

- **Screen shake:** `state.shake` via `triggerShake()` — on Boss death and Cannon AOE.
  Applied as a camera offset in render3d.js; the UI doesn't shake.
- **Flash:** `state.flashTimer = 0.4` — white rect over game area, alpha fades out.
- **Danger border:** 4 gradient edge strips, alpha = `Math.sin(Date.now()/220)` pulsing.
  Shown when `state.lives <= 5`.
- **Boss HP bar:** smooth `displayHp` interpolation toward actual `hp`. Drawn below
  wave banner, above game area. Its gradient stops must stay within 0–1 (clamped), or
  `addColorStop` throws and freezes the game loop.
- **Wave banner:** `state.banner` + `state.bannerTimer`. Centered above game area.

## Audio

`Audio` object in audio.js. Web Audio API, created on the first pointerup or key press.
Everything is synthesised (no sound files):
- **Graph:** each sound goes through its own `StereoPanner` into `sfxBus`, with a reverb send
  (a generated impulse). Music goes through `musicLevel` (mood, pause duck, fades) into
  `musicBus`. Both feed `master` (mute), then a compressor. One 4s noise buffer is shared by
  every noise sound.
- **Voices:** `MAX_VOICES` (48) caps sources playing at once. Ordinary effects are dropped
  past it; stingers, UI and life-lost sounds (`ready(true)`) are not. Shots have a minimum
  gap per tower type (`SHOT_GAP`) instead of one shared cooldown.
- **Panning:** `panAt(x, y)` uses `Render3D.project`, so stereo follows the rotated camera.
- **`Audio.update(state, rawDt)`** runs every frame from game.js `update()` and only reads
  state. It drives:
  - the music scheduler (16th-note steps, 0.2s lookahead);
  - the mood: `menu` / `build` / `fight` / `boss` (Boss alive) / `end` (game over or victory);
  - theme ambience (`AMBIENCE`: looping filtered noise plus random events such as birds or
    lava crackle), rebuilt when the map's theme changes;
  - the Laser hum (one shared loop, louder with more active beams);
  - the portal hum (louder in fights, surges on a Boss entrance);
  - countdown ticks for the last 3 seconds;
  - the Healer shimmer.
- **Music:** `MUSIC` holds per-theme root, scale, 4-chord progression, tempo and arpeggio
  voice. Pads and arpeggio always; bass in fights; drums in fights; a brass riff with Bosses.
  Mood changes wait for a bar line, except the fade to and from `end`.
  Each song plays through its own bus (`newSongBus`); a restart fades the old one out so its
  already-scheduled pads don't clash with the new key. `update()` restarts the song when
  leaving the menu or an end screen and when the theme changes; `stopMusic()` restarts it on
  quitting to the menu. Pause ducking follows `state.paused`. Loop levels and pans go
  through `glide()`, which only schedules when the target changes.
- **Events** (call sites in game.js, plus `stomp` in render3d.js's `stomp()`):
  `shoot(type, x, y)` (when `t.shots` goes up, so Tesla is included), `hit(source, x, y)`,
  `explosion(x, y)`, `enemyDeath(type, x, y)`, `bossRoar(x, y)`, `stomp(x, y)`,
  `towerPlace(x, y)`, `lifeLost()`, `income()`, `upgrade()`, `sell()`, `waveStart()`,
  `waveComplete()`, `gameOver()`, `victory()`, `click()` (menu, sidebar, overlay buttons,
  selecting a tower).
- **Settings:** `Audio.muted` (saved in `td_muted`; also suspends the context),
  `Audio.musicVolume` / `Audio.sfxVolume` (0–1, saved in `td_vol`). The context is suspended
  while the tab is hidden.
- **Sound panel:** the sidebar's Sound button toggles `state.showSound`. The panel is drawn
  over the map's bottom-right corner (`SOUND_PANEL`, `drawSoundPanel`, `soundPanelHit` in
  ui.js). A click outside closes it, and on the map that click is used up. `M` mutes.
- `Audio.debug` returns `{ctx, master, voices}` for console testing (e.g. attach an
  `AnalyserNode` to `master` to measure levels; a busy fight peaks around 0.6–0.85 before the
  compressor).

## Save System

`saveGame()` / `loadSave()` / `hasSave()` / `clearSave()` use `localStorage('td_save')`.
Saves between waves (build/countdown phase only). Stores: mapIndex, difficulty, gold,
lives, waveIndex, endlessMode, tower list (type/col/row/level/priority/invested). Saves
without endlessMode follow the menu toggle.

Leaderboard: `saveScore()` / `getScores()` → `'td_lb'` (top 10, regular).
`saveEndlessScore()` / `getEndlessScores()` → `'td_endless_lb'` (top 10, endless).

## Known Quirks

- `rAF` pauses when the preview tab is hidden or during eval calls — use the `step()`
  helper above, and don't trust a screenshot to show the latest frame.
- The sandbox cannot read files from the project directory (`open()` gives PermissionError).
  Always sync to `/tmp/td-game` before starting the preview server.
- `TOWER_INFO_Y` is computed at module load time from `Object.keys(TOWER_DEFS).length`,
  so adding/removing towers automatically adjusts all panel positions.
- `gameLoop` schedules the next frame first and runs `update`/`draw` in a try/catch, so an
  exception costs one frame instead of freezing the game. Each distinct error is logged to
  the console once (`Error in the game loop…`), so a bug that fires every frame can look
  like a single glitch: check the console. `draw()` starts with `ctx.reset()`, so a frame
  that threw halfway can't leave 2D state behind. The `step()` helper calls
  `update`/`draw` directly, so errors there still throw (useful when testing).
 
## Editing code

Always get explicit confirmation from the user before editing code. Describe the intended code change and wait for approval before modifying source files.

## Presenting options

Number anything the user might pick from — questions, options, brainstorms, suggestion lists, audit findings, feature ideas. Letter the options within a numbered question (`a.`, `b.`, …). Never number both — replies like `1, 1` are ambiguous. Bullets only for inert lists (e.g. "files I changed") where no item is a candidate for follow-up.

## Git identity and email privacy

Never let a real email reach anything published — commit metadata included. Commit with the GitHub login as the author name and the GitHub noreply address as the email.

```
L=$(gh api user -q .login) && E=$(gh api user -q '"\(.id)+\(.login)@users.noreply.github.com"') &&
case "$L" in ''|*[!A-Za-z0-9-]*) echo "not a GitHub login: $L" >&2; false ;; esac &&
case "$E" in [0-9]*+*@users.noreply.github.com) true ;; *) echo "not a noreply address: $E" >&2; false ;; esac &&
git -c user.name="$L" -c user.email="$E" commit -q -F - <<'EOF'
```

`git config user.email` is usually already the noreply form; overriding it with a "real" address is how the leak happens. Check before committing and after pushing — the public API is what counts, not the local repo:

```
gh api "repos/<owner>/<repo>/commits?per_page=100&sha=main" -q '.[].commit.author.email' | sort -u
```

