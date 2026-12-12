# Silo-Chute Heliostat

A responsive 10-level 2D HTML5 Canvas action-platformer built with vanilla JavaScript ES modules, CSS3, and procedural Web Audio.

## Run locally

Browser ES modules must be served over HTTP rather than opened directly as a `file://` URL. From this project root, use any static HTTP server:

- **VS Code Live Server:** Open the workspace and click **Go Live**.
- **Python 3:** `py -m http.server 8000` (or `python -m http.server 8000`)
- **Node.js:** `npx serve .`

Then open <http://localhost:8000> in a browser. No package manager, framework, or external runtime dependency is required.

## Controls

- **Move:** `A` / `D` or `ArrowLeft` / `ArrowRight`
- **Jump:** `Space`
- **Attack:** `J` / `X`
- **Interact:** `E` (switches and elevators)
- **Pause / Resume:** `Escape` or `P`

## Highlights

- Logical Canvas resolution `960 × 540` with responsive 16:9 high-DPI scaling.
- 10-level campaign with themed environments, moving platforms, switches/doors, elevators, and checkpoints.
- 4 enemy archetypes (`walker`, `fast`, `heavy`, `flyer`), 5 hazard types, 5 power-ups, and a Level 10 boss encounter (**The Grain Warden**).
- Full menu suite: Title (`Start game`, `Continue`, `Level select`, `Audio settings`, `About & controls`, `Reset progress`) and Pause overlay.
- Versioned `localStorage` persistence for campaign progress, best scores, boss rewards, and audio preferences.
- Procedural Web Audio music tracks (`menu`, `gameplay`, `boss`, `victory`) and 29 sound effects.

## Documentation

- [FINAL_GAME_DOCUMENTATION.md](./FINAL_GAME_DOCUMENTATION.md) — Architecture, controls, levels, and setup.
- [GAME_FEATURES.md](./GAME_FEATURES.md) — Complete feature inventory.
- [FINAL_TESTING_REPORT.md](./FINAL_TESTING_REPORT.md) — Verification results and manual test checklist.
- [FINAL_RELEASE_NOTES.md](./FINAL_RELEASE_NOTES.md) — v1.0.0 release summary and known limitations.
