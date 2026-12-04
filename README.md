# 👻 Boo-gotchi

**A 1990s virtual pet, resurrected as a haunted ghost companion.**

Boo-gotchi is a Kiroween 2026 hackathon entry in the **Resurrection** category:
the Tamagotchi-style virtual pet, brought back to life as a little ghost that
lives in your browser. Adopt it, feed it, play with it, keep it clean, tuck
it in at night — and watch it evolve from a ghost egg into a Poltergeist.

**Live demo:** https://nbruzhou-jpg.github.io/boo-gotchi/
*(GitHub Pages — enable in repo Settings if the link is not live yet)*

## How to play

1. **Adopt** — give your ghost a name (default "Boo").
2. **Care for it** — four stats decay in real time, even with the tab closed:
   - 🍬 Hunger (fullness) — Feed it
   - 😊 Happiness — Play with it
   - ⚡ Energy — let it Sleep
   - 🧼 Cleanliness — give it a scrub
3. **Evolve** — Egg (0–10 min) → Baby Ghost (10–60 min) → Ghost (1–12 h) →
   Poltergeist (12 h+, needs average care ≥ 55).
4. **Play the mini-game** — *Catch-the-Ghost*: 20 seconds, click the ghost
   as fast as you can. Each catch is +2 happiness; your best score is saved.
5. **Day / night** — the attic scene follows your local time (day 06:00–18:00).
6. **Check the diary** — your ghost logs everything it does.

Your ghost is saved automatically in your browser (localStorage). No account,
no server, no ads.

## Run locally

Just open `index.html` in a browser — or serve it statically:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Tech

Vanilla HTML + CSS + JavaScript in a single file. No framework, no build step,
no backend, no external images or fonts — all ghost art is hand-drawn inline
SVG, so the app works fully offline from any static host.

Spec-driven development with Kiro: see [`.kiro/specs/boo-gotchi/`](.kiro/specs/boo-gotchi/)
(requirements, design, tasks) and [`.kiro/steering/`](.kiro/steering/).

## Kiroween 2026

- Hackathon: [Kiroween 2026](https://kiroween.devpost.com) (AWS Kiro on Devpost)
- Category: Resurrection
- Submission period: October 30 – December 4, 2026
- Built brand-new during the submission period with Kiro.

## License

MIT — see [LICENSE](LICENSE).
