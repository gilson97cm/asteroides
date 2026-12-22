# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Asteroids arcade clone in plain HTML5 Canvas and JavaScript. No dependencies, bundler, `package.json`, linter or tests: this is deliberate, so don't introduce tooling unless asked.

## Running

Open `index.html` directly in a browser, or serve it at `http://localhost:3000`:

```bash
npx serve .
```

`game.js` is a classic script, not an ES module. Keep it that way: `import`/`export` would break opening the page via `file://`.

## Architecture

All game logic lives in `game.js`, using top-level globals.

- **Loop:** `loop(ts)` → `update(dt)` → `draw()` via `requestAnimationFrame`. `dt` is in seconds, capped at 0.05. Speeds are in px/s and timers in seconds, except the ship's `DRAG`, which is applied once per frame and so depends on the frame rate.
- **State machine:** `state` is `'playing' | 'dead' | 'gameover'`, and `update()` has an early-return branch for each non-playing state. Each branch updates only some entities (`dead`: asteroids and particles; `gameover`: particles only), so a new entity type must be added to every branch where it should keep moving.
- **Entities:** `Bullet`, `Asteroid`, `Ship` and `Particle` share an informal `update(dt)` / `draw()` / `dead` interface with no base class. Entities are removed by setting `dead = true`, then filtering the arrays in `update()`. New entity arrays must also be reset in `initGame()`, and in `nextLevel()` if they shouldn't carry over.
- **Asteroid sizes:** `size` (3 = large, 1 = small) indexes the parallel arrays `RADII`, `SPEEDS` and `POINTS`; index 0 is unused. `split()` returns two asteroids of `size - 1`.
- **Toroidal space:** everything except particles wraps at the edges via `wrap()`. Collisions use plain `dist()`, which does not account for wrapping.
- **Input:** `keys[code]` is for held keys. `pressed(code)` is for single presses and consumes the press, so a second call in the same frame returns false.
- **Canvas size:** 800×600 is set both in `index.html` and as `W`/`H` in `game.js`; keep them in sync.

## Conventions

- Code comments, UI text and the README are in Spanish; identifiers are in English.
- The README mentions power-ups and a shooting star ("estrella fugaz"), but both were removed from the game (commit `13e713f`).
