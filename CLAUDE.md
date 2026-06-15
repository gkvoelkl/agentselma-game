# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the Game

No build step required. Open `index.html` directly in a browser:

```bash
open index.html          # macOS
xdg-open index.html      # Linux
```

There are no npm packages, bundlers, or external dependencies — pure vanilla JavaScript.

## Project Structure

```
index.html      # The entire game
README.md
```

The entire game lives in `index.html` (~1112 lines). All JavaScript, CSS, and assets are inline — no external dependencies, no build pipeline.

## Architecture Overview

The game is a pixel-art homage to Elevator Action, metaphorically set inside the OpenClaw AI architecture. All configuration and logic are in `index.html`.

### Key Sections (by line range)

| Lines | Section |
|-------|---------|
| 1–90 | HTML layout: canvas + touch button grid |
| 91–117 | Constants: canvas size, color palette (`COL`), tile sizes |
| 119–327 | Sprite definitions (`sheet()` + pixel art arrays for all characters) |
| 328–395 | Level geometry: `FLOORS`, `SHAFTS`, `DOORS`, `TERMINAL`, `CHANNELS` |
| 361–372 | Difficulty curve: `LEVELS[0..7]` — token budget, bug count/speed, hunters, routing |
| 396–437 | Game state initialization (`resetGame`, `resetLevel`, player object) |
| 439–443 | Particle system |
| 445–458 | Web Audio API sound engine (`beep()`) |
| 460–529 | Input handling: touch buttons + keyboard, edge detection |
| 531–786 | Core game logic: movement, collisions, door/terminal/channel interactions, elevator physics, bug regression timers |
| 787–1083 | Rendering pipeline: sky, building, sprites, HUD, overlays (title/levelclear/gameover/win/pause), scanline CRT effect |
| 1084–1112 | `requestAnimationFrame` game loop |

### Game States

`title` → `play` → `levelclear` → `play` (next level) → `win`  
At any point: `over` (game over), `paused`

### Building Layout

- **ROOF**: 4 channel drone landing pads (WhatsApp, Telegram, Web, Terminal)
- **5F–1F**: Gateway and PI Framework floors with red doors hiding context documents
- **GF**: Chat Model (LLM terminal) — player queries here after collecting documents

### Difficulty Progression (8 levels)

Each entry in `LEVELS` controls: token budget, bug count, bug speed multiplier, regression timer (dead bug respawn), hunter presence (level 5+), routing requirement (level 3+).

### Sprite System

`sheet(pixels, palette)` converts a 2D character grid into an `ImageData`-backed canvas sprite. All sprites (player 3-frame walk, bugs 2-frame, hunters 2-frame, drones 2-frame) are defined as character arrays with named palette keys (`PM`, `BM`, `HM`, etc.).

### Collision Detection

- Player vs bugs/hunters: 17px proximity
- Patches vs targets: 14px proximity
- Door/channel interaction triggers: 32px / 30px

## Editing Guidelines

- The `COL` object (around line 111) is the single source of truth for all colors.
- `LEVELS` array (around line 362) is where difficulty tuning happens.
- The rendering pipeline (lines 787–1083) uses raw `CanvasRenderingContext2D` calls — no drawing library.
- Audio uses the Web Audio API; `beep(freq, dur, type)` is the sole audio primitive.
