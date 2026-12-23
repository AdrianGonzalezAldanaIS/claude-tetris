# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Tetris in vanilla JavaScript + HTML5 Canvas (course project; README and UI text are in Spanish). There is no `package.json`, bundler, linter or test suite — nothing to install, build or test.

## Running

Open `index.html` directly in a browser, or serve the folder statically (e.g. `python -m http.server 8000`, then visit `http://localhost:8000`). Verification is manual, by playing in the browser.

## Architecture

Three files: `index.html` (DOM + two canvases), `style.css`, and `game.js` (all logic, a single `'use strict'` script loaded as a classic script, no modules).

`game.js` is organised around module-level mutable state (`board, current, next, score, lines, level, paused, gameOver, lastTime, dropAccum, dropInterval, animId`) that is reset in `init()`. Key points that span the file:

- **Piece/board encoding**: `PIECES[type]` is a square matrix whose non-zero cells hold the piece's type index (1–7), which doubles as the index into `COLORS`. The board is a `ROWS × COLS` matrix of 0 or those same indices, so merging a piece just copies its cell values.
- **Piece lifecycle**: `spawn()` promotes `next` to `current`, rolls a new `next`, and calls `endGame()` if the new piece already collides. Every placement path (gravity in `loop`, `softDrop`, `hardDrop`) goes through `lockPiece()` → `merge()` → `clearLines()` → `spawn()`.
- **Rotation**: `rotateCW` produces a new matrix; `tryRotate` tests it against horizontal kicks `[0, -1, 1, -2, 2]` and silently rejects the rotation if none fit. There is no SRS table and no floor/ceiling kick.
- **Game loop**: `loop(ts)` uses `requestAnimationFrame`, accumulates `dropAccum`, and drops one row when it exceeds `dropInterval`. `clearLines()` owns score/level progression: `level = floor(lines/10)+1`, `dropInterval = max(100, 1000 - (level-1)*90)`.
- **Input**: a single `keydown` listener on `document` (uses `e.code`, so it is layout-independent). `P` is handled before the `paused || gameOver` guard.
- **Rendering**: `draw()` repaints everything each frame (grid, board, ghost via `ghostY()` at alpha 0.2, current piece). `drawNext()` renders to the separate `#next-canvas` (4×4 cells, 30px) and is only called from `spawn()`.

## Gotchas

- Canvas dimensions are hard-coded in `index.html` (`#board` is 300×600, `#next-canvas` is 120×120). If you change `COLS`, `ROWS` or `BLOCK` in `game.js`, update the `width`/`height` attributes to match (`COLS*BLOCK` × `ROWS*BLOCK`).
- The overlay's only button (`#restart-btn`) always calls `init()`, so on the PAUSA overlay it restarts the game rather than resuming; resuming is done with `P`.
- `endGame()` calls `cancelAnimationFrame(animId)`, but when game over is triggered from inside `loop` (via `lockPiece` → `spawn`), `loop` then schedules another frame, so the render loop keeps running after game over (input and gravity-driven state are guarded only by the `gameOver` flag in the key handler, not in `loop`). Keep this in mind when touching the loop or end-of-game logic.
