# Boo-gotchi — Tasks

Spec-driven build checklist (Kiro spec workflow: requirements → design → tasks).

## 1. Scaffold
- [x] Create single-file static app `index.html` (inline CSS + JS, no build step)
- [x] Add MIT `LICENSE`, `README.md`, and `.kiro/` spec + steering docs
- [x] Keep `/.kiro` visible at repo root (not in `.gitignore`)

## 2. Core pet loop
- [x] Adoption screen: name input (default "Boo") + Adopt button
- [x] Stats: hunger / happiness / energy / cleanliness, 0–100, with bars
- [x] Elapsed-real-time decay (per-minute rates, 480-minute catch-up cap)
- [x] 5-second tick: re-apply decay, re-render

## 3. Care actions
- [x] Feed / Play / Clean with fixed stat effects + floating "+N" feedback
- [x] Sleep toggle: energy regenerates, other decay halved, actions disabled
- [x] Diary log (newest first, max 6, timestamped)

## 4. Evolution
- [x] Stages: Egg → Baby Ghost → Ghost → Poltergeist (age + care-gated)
- [x] Evolution progress bar with next-stage text
- [x] Inline SVG ghost art per stage, with happy / sad / sleeping faces

## 5. Mini-game
- [x] Catch-the-Ghost: 20 s timer, random-spawn target, click to score
- [x] +2 happiness per catch, persistent best score

## 6. Atmosphere
- [x] Day/night cycle from local time (sun/moon, twinkling stars)
- [x] Status line derived from ghost state
- [x] localStorage persistence + restore on reload
- [x] `window.__boogotchi` handle for automated verification

## 7. Ship
- [x] Verify locally in headless Chromium (adopt, actions, game, persistence)
- [x] Create public GitHub repo `boo-gotchi`
- [x] Push snapshot to `main`
- [ ] Enable GitHub Pages (main, root) — pending: no Pages API in the
      connected GitHub MCP; needs one browser step in repo Settings
- [ ] Verify live Pages URL loads and plays
