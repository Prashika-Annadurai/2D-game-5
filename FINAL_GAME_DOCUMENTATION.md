# Silo-Chute Heliostat — Final Game Documentation

**Version:** 1.0.0 (Phase 25 Release)  
**Technology Stack:** HTML5 Canvas 2D, CSS3, Vanilla JavaScript (Browser ES Modules)  
**Runtime Dependencies:** None (zero external packages or build step required)

---

## 1. Overview

**Silo-Chute Heliostat** is a 2D action-platformer set across a 10-level grainworks campaign. Players traverse terraced elevator chambers, ruins, caverns, and sky platforms, collecting coins and gems, activating switches and elevators, using temporary power-ups, overcoming environmental hazards and enemies, and defeating the final boss (**The Grain Warden**) in Level 10.

---

## 2. Controls

| Action | Keys / Input | Notes |
| --- | --- | --- |
| Move Left / Right | `A` / `D` or `ArrowLeft` / `ArrowRight` | Smooth acceleration, deceleration, and facing |
| Jump | `Space` | Includes coyote time and jump buffering |
| Attack | `J` or `X` | Melee strike against enemies and boss |
| Interact | `E` | Activates nearby switches and elevators |
| Pause / Resume | `Escape` or `P` | Freezes simulation, timers, and gameplay music |
| Back from Submenus | `Escape` | Returns from About, Level Select, or Audio Settings |
| UI Navigation | `Tab`, `Enter`, `Space`, Arrow keys, Mouse | Visible `:focus-visible` outlines; UI focus ignores gameplay keys |

---

## 3. Architecture

The codebase is organized as native browser ES modules under `src/`:

- `src/main.js` — Entry point mounting the canvas and UI container.
- `src/config.js` — Logical resolution (`960x540`), world width, `GAME_STATES`, player physics, and collectible score constants.
- `src/core/`:
  - `game.js` — Main fixed-timestep (`1/60s`) game loop, state transitions, HUD rendering, collision wiring, audio synchronization, and `destroy()` teardown.
  - `gameState.js` — State machine (`title`, `playing`, `paused`, `boss-intro`, `boss-reward`, `game-over`, `level-complete`, `victory`, `level-select`, `audio-settings`, `about`).
  - `levelData.js` & `levelManager.js` — 10-level campaign definitions and progression tracking.
  - `progressManager.js` — Versioned `localStorage` persistence (`silo-heliostat.progress.v1`, schema v3) with corrupted-save backup (`silo-heliostat.progress.v1.invalid-backup`).
  - `audioManager.js` — Procedural Web Audio synthesizer for 4 music tracks (`menu`, `gameplay`, `boss`, `victory`), 29 sound effects, voice caps, cooldowns, and `silo-heliostat.audio.v1` persistence.
  - `abilityManager.js`, `rewardManager.js`, `score.js`, `camera.js` — Temporary power-up timers, one-time boss reward claiming, scoring, and bounded smooth camera.
- `src/entities/` — `player.js`, `enemies.js`, `enemyConfig.js`, `boss.js`, `collectibles.js`, `hazards.js`, `powerUps.js`, `powerUpConfig.js`, `movingPlatforms.js`, `interactiveEnvironment.js`.
- `src/environment/world.js` & `src/rendering/` — `canvas.js` (high-DPI 16:9 scaling), `scene.js` (cached themed backgrounds), `grid.js`, `visibility.js` (camera culling).
- `src/ui/screens.js` & `css/` (`main.css`, `layout.css`, `ui.css`) — Responsive menus, Level Select, Pause overlay, About & Controls, Audio Settings, Boss Intro/Reward, Game Over, and Victory screens.

---

## 4. Ten-Level Campaign

| Level | Name | Theme | Key Mechanics & Enemies |
| --- | --- | --- | --- |
| 1 | Beginner Valley | `grassland` | Intro platforms, coins/gems/bonus, Speed Boost, Walker enemy, static hazard |
| 2 | Rocky Path | `rock` | Switch & door puzzle, Health Restore, 2 Walkers, timed hazard |
| 3 | Floating Gardens | `garden` | Moving platform, Jump Boost, Flyer & Fast enemy, moving hazard |
| 4 | Wooden Bridge | `bridge` | Elevated wood platforms, Shield power-up, Walker, Flyer, Fast enemy, floor hazard |
| 5 | Crystal Cavern | `crystal` | Checkpoint (`Crystal rest point`), Score Multiplier, Heavy enemy, falling hazard |
| 6 | Sky Platforms | `sky` | Elevator (`Sky lift`), Speed Boost & Shield, 3 Flyers, Heavy enemy, moving & timed hazards |
| 7 | Dangerous Hills | `hills` | Health Restore, Heavy, Fast & 2 Flyers, static & floor hazards |
| 8 | Ancient Ruins | `ruins` | Moving platform, Jump Boost & Score Multiplier, Fast, Heavy & 2 Flyers, falling & timed hazards |
| 9 | Final Ascent | `mountain` | Vertical ascent, Score Multiplier, Heavy, Fast & 3 Flyers, moving & timed hazards |
| 10 | Ultimate Challenge | `final` | Boss encounter: **The Grain Warden** (14 HP, 500-point reward), Score Multiplier & Health Restore, Fast, Heavy & 3 Flyers, timed hazard |

---

## 5. How to Run Locally

Serve the project root over HTTP (do not open `index.html` via `file://`):

- **VS Code Live Server:** Open the folder and click **Go Live**.
- **Python 3:** `py -m http.server 8000` (or `python -m http.server 8000`)
- **Node.js:** `npx serve .`
- **Windows PowerShell:** Use `System.Net.HttpListener` to serve static files from the project root.

Then open `http://localhost:8000` in a modern browser.
