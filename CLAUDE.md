# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A collection of single-file browser games. Each game is a self-contained `.html` file with no build step, no external dependencies, and no package manager. Open any file directly in a browser to play.

## Running the Games

```bash
open shooter.html      # macOS — opens in default browser
open tictactoe.html
```

There is no build, lint, or test toolchain. Development is: edit the file, refresh the browser.

## Architecture Pattern

Every game follows the same single-file structure:
1. **`<style>`** — all CSS inline, dark retro aesthetic (`#0d0d1a` / `#1a1a2e` backgrounds, `#e94560` accent)
2. **`<canvas>`** — 800×600 for shooter, DOM elements for tictactoe
3. **`<script>`** — all game logic in one block

### shooter.html structure
- **Constants & config** at the top: `W=800`, `H=600`, `STATE` enum, `LEVELS[]` array, `ENEMY_TYPES[]`
- **State machine**: `gameState` variable cycles `MENU → PLAYING → LEVEL_COMPLETE → PLAYING → GAME_OVER → MENU`. Transitions go through `setState(newState)` which calls `initLevel()` on `PLAYING`
- **Entity objects**: plain JS objects (`player`, entries in `enemies[]`, `bullets[]`, `particles[]`) — no classes
- **Game loop**: `update(dt)` then `draw()` per `requestAnimationFrame`. `dt` is capped at `0.1s`
- **Rendering order**: background → bullets → enemies → player → particles → HUD → state overlay
- **Input**: `keys{}` map for keyboard, `mouse{x,y,down}` for aim/fire — all on raw DOM events

### tictactoe.html structure
- DOM-based (no canvas), manipulates grid cells directly
- AI uses minimax

## Git & GitHub

- Remote: `https://github.com/MisterPynk/claude-code-test` (branch `main`)
- Commit and push after every meaningful change
- Commit message format: imperative subject line, blank line, brief bullet points if needed
