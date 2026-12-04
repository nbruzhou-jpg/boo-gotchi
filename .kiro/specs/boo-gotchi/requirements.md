# Boo-gotchi — Requirements

Kiroween 2026 · Category: **Resurrection** — resurrecting the 1990s virtual pet
(Tamagotchi-style) as a haunted ghost companion web app.

## User stories

### US-1 — Adopt a ghost
- **WHEN** a first-time visitor opens the app, **THEN** they see an adoption screen
  with a name field (default "Boo") and an Adopt button.
- **WHEN** they adopt, **THEN** a ghost egg appears with starting stats and the
  adoption is logged in the ghost diary.

### US-2 — Care stats that decay over time
- **WHEN** time passes (real elapsed time, including while the tab is closed),
  **THEN** hunger, happiness, energy and cleanliness decay at fixed per-minute
  rates, clamped to 0–100.
- **WHEN** the ghost is sleeping, **THEN** energy regenerates and the other
  stats decay at half rate.

### US-3 — Care actions
- **WHEN** the user taps Feed / Play / Clean, **THEN** the matching stats change
  by fixed amounts, a floating "+N" feedback appears, and a diary entry is added.
- **WHEN** the ghost is sleeping, **THEN** Feed / Play / Clean are disabled and
  only Wake is available.

### US-4 — Evolution stages
- **WHEN** the ghost ages, **THEN** it evolves: Egg (0–10 min) → Baby Ghost
  (10–60 min) → Ghost (1–12 h) → Poltergeist (12 h+ with average care ≥ 55).
- **WHEN** care is too low at the Poltergeist threshold, **THEN** it stays a
  Ghost until average care recovers; the evolution bar always shows progress
  toward the next stage.

### US-5 — Catch-the-Ghost mini-game
- **WHEN** the user starts the game, **THEN** a 20-second timer runs and a ghost
  target pops up at random positions in the arena.
- **WHEN** the user clicks the target, **THEN** score increases by 1 and
  happiness increases by 2; the best score persists.

### US-6 — Day / night cycle
- **WHEN** the local time is 06:00–18:00, **THEN** the app shows a day scene
  (sun, light sky); otherwise a night scene (moon, twinkling stars).

### US-7 — Persistence
- **WHEN** the user reloads or reopens the page, **THEN** the ghost, its stats
  (decayed by elapsed time), diary and best score are restored from
  localStorage. No server or account is required.

### US-8 — Offline static hosting
- **WHEN** the app is served from any static host (GitHub Pages), **THEN** it
  works fully offline: no external images, fonts, scripts or network calls.
  All art is inline SVG/CSS.

## Non-functional requirements

- NFR-1: Single static page; no build step, no backend, no paid services.
- NFR-2: Works in a modern browser with JavaScript enabled; degrades to the
  adoption screen if localStorage is unavailable.
- NFR-3: The repository root must contain a visible `/.kiro` directory
  (hackathon rules); it must NOT be added to `.gitignore`.
- NFR-4: Brand-new project created during the Kiroween 2026 submission period
  (Oct 30 – Dec 4, 2026).
