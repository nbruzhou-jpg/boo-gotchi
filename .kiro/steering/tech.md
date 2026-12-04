# Tech steering — Boo-gotchi

- **Stack:** vanilla HTML + CSS + JavaScript in a single `index.html`.
  No framework, no bundler, no build step, no backend.
- **No external assets:** all art is inline SVG/CSS; system font stack only.
  The app must work fully offline from any static host (GitHub Pages).
- **Persistence:** `localStorage` key `boogotchi-save-v1`, JSON. Decay is
  computed from real elapsed time (`lastTick`), capped at 480 minutes of
  catch-up per load.
- **Compatibility:** modern evergreen browsers with JavaScript enabled.
  If `localStorage` throws, the app still renders the adoption screen.
- **Verification hook:** `window.__boogotchi` exposes `{ state, version }`
  so automated checks can inspect live state without touching the UI.
