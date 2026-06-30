# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the game

Open `index.html` directly in a browser, or serve locally:

```bash
npx serve .
# then open http://localhost:3000
```

No build step, no dependencies, no package.json.

## Architecture

Everything lives in two files: `index.html` (canvas setup only) and `game.js` (all logic, ~424 lines).

**Game loop** — `requestAnimationFrame` drives `loop(ts)`, which calls `update(dt)` then `draw()`. `dt` is capped at 0.05 s to avoid tunneling on tab blur.

**Classes** (all in `game.js`):
- `Ship` — player, handles thrust/rotation/shooting/invincibility blink
- `Asteroid` — irregular polygon, size 1–3 (`RADII`/`SPEEDS`/`POINTS` arrays indexed by size); `split()` returns two size-1 children
- `Bullet` — TTL-based projectile with toroidal wrapping
- `Particle` — explosion spark, fades by `ttl/life` alpha

**Global state**: `ship`, `bullets`, `asteroids`, `particles` arrays; `score`, `lives`, `level`; `state` string (`'playing' | 'dead' | 'gameover'`); `deadTimer` countdown.

**Input**: `keys` map (held state) + `justPressed` map (consumed on read via `pressed(code)`). `justPressed` is the edge-detect mechanism — read it exactly once per frame per action.

**Toroidal space**: `wrap(v, max)` handles all position wrapping. Canvas is fixed at `W=800 × H=600`.

**Collision**: circle vs circle — `dist(a, b) < a.radius + b.radius`. Ship collision uses `* 0.82` fudge factor on asteroid radius for forgiveness.

**Level progression**: when `asteroids.length === 0`, `nextLevel()` increments level and spawns `3 + level` large asteroids.
