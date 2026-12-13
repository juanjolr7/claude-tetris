# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

No build, lint, package manager or test suite. There is no `package.json`. Do not add one unless asked.

- Run: open `index.html` directly, or serve the folder statically (e.g. `python3 -m http.server 8000`, then `http://localhost:8000`). Opening the file directly works because the game uses no modules or fetch calls.
- Verify changes: reload the page in the browser and play. There are no automated tests.

## Architecture

Three static files, no modules, no globals beyond the script's own top-level `const`/`let`:

- `index.html` defines the DOM the script expects by id: `#board` (main canvas), `#next-canvas`, `#score`, `#lines`, `#level`, `#overlay`, `#overlay-title`, `#overlay-score`, `#restart-btn`. `game.js` looks these up at load time with `getElementById`. Renaming any id breaks the game silently or throws at startup.
- `style.css` only styles the page and the overlay (`.hidden` toggles it). Gameplay never touches CSS.
- `game.js` holds all logic. It runs once at load (`init()` is the last line), so there is no entry point to call.

### State and data model (`game.js`)

- All mutable game state is a set of top-level `let` variables: `board`, `current`, `next`, `score`, `lines`, `level`, `paused`, `gameOver`, `lastTime`, `dropAccum`, `dropInterval`, `animId`. Functions mutate these directly; there is no state object or event bus.
- `board` is `ROWS × COLS` (20 × 10) of integers: `0` empty, `1–7` the piece type that locked there. Colors come from `COLORS[type]`.
- A piece is `{ type, shape, x, y }`. `shape` is a square matrix of the same integers, `PIECES[type]` is the template. `x`/`y` is the top-left of the matrix in board coordinates; cells with value `0` in the matrix are ignored.
- Rotation is recomputed from the current shape with `rotateCW`, so the shape carries the orientation. There is no rotation table.

### Frame and input flow

- `loop(ts)` is a `requestAnimationFrame` loop. It accumulates `dt` into `dropAccum`; when it reaches `dropInterval` the piece falls one row, or `lockPiece()` runs if it cannot. Every frame ends with `draw()`.
- Keyboard input is handled in one `keydown` listener that works on `e.code`. `KeyP` is handled before the pause/game-over guard; everything else is ignored while `paused` or `gameOver`. Each handled key calls `updateHUD()` at the end.
- Pause works by cancelling the animation frame and resuming with a fresh `lastTime`. Resuming therefore does not give the piece a burst of accumulated drop time.

### Lock, clear, spawn

The path that changes the board is always the same, and new behavior usually belongs in it:

`lockPiece()` → `merge()` (write piece into `board`) → `clearLines()` (remove full rows, add score, recompute level and `dropInterval`) → `spawn()` (promote `next`, generate a new `next`, call `endGame()` if the new piece collides immediately) → `drawNext()`.

Hard drop, soft drop and gravity all converge on `lockPiece()`. Scoring for hard and soft drop is added at the call site, not in `lockPiece()`.

### Collision and rotation

- `collide(shape, ox, oy)` is the only collision check. Every move, drop and rotation test goes through it, so bounds and stacking rules live in one place.
- `tryRotate()` tries the rotated shape at offsets `[0, -1, 1, -2, 2]` and keeps the first one that does not collide. This is the wall-kick logic; changing kick behavior means editing that array.
- `ghostY()` is computed by repeatedly calling `collide`. It runs on every `draw()` call, so it is part of the per-frame cost.

### Scoring and level

- Line points are `LINE_SCORES[n] × level`, with the level in effect before the clear recomputes. Hard drop adds 2 per row travelled, soft drop adds 1 per row.
- `level = floor(lines / 10) + 1`, and `dropInterval = max(100, 1000 − (level − 1) × 90)`. Both are set inside `clearLines()`. The starting interval `1000` is also hard-coded in `init()`.

### Rendering

- `draw()` clears and redraws the whole board every frame: grid, locked cells, ghost (alpha 0.2), current piece. There is no dirty tracking.
- `drawBlock()` is shared by the main canvas and the preview canvas (`drawNext`). The preview uses its own block size (`NB = 30`) and centers the piece in a 4 × 4 area.
- Canvas pixel sizes in `index.html` must match `COLS × BLOCK` and `ROWS × BLOCK` (300 × 600). Changing those constants in `game.js` without editing the HTML distorts the board.

## Conventions

- UI text, README, and comments are in Spanish. Keep new user-facing text in Spanish to match.
- Code identifiers and comments use English-style names (`collide`, `lockPiece`) with some Spanish comments in `COLORS`. Follow the surrounding style.
- The file runs in strict mode (`'use strict';`) and uses ES6+ features with no transpilation. Do not introduce syntax that older browsers cannot run without a reason.
