# Silo-Chute Heliostat — Game Features

## Core Gameplay
- **Responsive 2D Platforming:** Smooth horizontal acceleration/deceleration, coyote time, jump buffering, and melee combat (`J` / `X`) with attack cooldown and knockback.
- **10-Level Campaign:** Progressive difficulty scaling across 10 distinct themed levels (`grassland`, `rock`, `garden`, `bridge`, `crystal`, `sky`, `hills`, `ruins`, `mountain`, `final`).
- **Boss Encounter:** Level 10 culminates in a telegraphed battle against **The Grain Warden** (`14` HP) with ground-slam and grain-burst attacks, boss intro card, health bar, and a one-time `500`-point reward.

## Entities & World Systems
- **Enemies:** Four distinct enemy archetypes (`walker`, `fast`, `heavy`, `flyer`) with patrol boundaries, chase/awareness behavior, and difficulty scaling per level.
- **Environmental Hazards:** Static, moving, falling, timed, and floor traps with telegraphing warnings before activation.
- **Interactive Environment:** Switches that unlock doors, multi-stop elevators, moving platforms, and mid-level checkpoints (e.g., Level 5 `Crystal rest point`).
- **Collectibles & Scoring:** Gold coins (`10` pts), blue gems (`25` pts), and purple bonus gems (`50` pts), with live HUD loot progress tracking.
- **Power-Ups & Temporary Abilities:** Speed Boost, Jump Boost, Shield (damage block with visual feedback), Health Restore, and Score Multiplier with independent HUD timers.

## UI, Menus & Accessibility
- **Complete Menu Flow:** Title screen (with campaign progress summary, `Start game`, `Continue` / `View completion`, `Level select`, `Audio settings`, `About & controls`, `Reset progress`).
- **Pause System:** `Escape` / `P` freezes simulation and gameplay music; provides `Resume`, `Restart level` (with confirmation), `Audio settings` (returns to Pause), and `Return to main menu` (with confirmation).
- **Canvas HUD:** Displays current level, health bar & numeric HP, score, coin/gem counts, loot progress, active ability timers, checkpoint saved notices, and interaction prompts.
- **Responsive & Accessible UI:** High-DPI 16:9 canvas scaling, narrow-screen layouts (`320px+`), `prefers-reduced-motion` support, `:focus-visible` outlines, and UI-focus input isolation.

## Audio & Persistence
- **Procedural Web Audio Engine:** Synthesized `menu`, `gameplay`, `boss`, and `victory` music tracks with smooth gain transitions, 29 sound effects, voice caps, and cooldowns.
- **Audio Preferences (`silo-heliostat.audio.v1`):** Independent Master, Music, and Effects volume sliders plus Mute toggle, persisted in `localStorage`.
- **Campaign Save System (`silo-heliostat.progress.v1`):** Persists unlocked levels, completed levels, best scores per level, campaign totals, and claimed boss rewards, with automatic schema migration and corrupted-save backup protection.
