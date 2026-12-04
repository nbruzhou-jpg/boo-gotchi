# Boo-gotchi — Design

## Overview

A single-page static web app (`index.html`, inline CSS + JS, zero dependencies).
State lives in `localStorage` under key `boogotchi-save-v1` and is decayed by
real elapsed time, so the pet keeps living while the tab is closed.

## State model

```js
{
  name: string,            // ghost name (max 16 chars)
  bornAt: number,          // epoch ms — drives age + evolution
  lastTick: number,        // epoch ms — drives elapsed-time decay
  stats: { hunger, happiness, energy, cleanliness }, // 0–100
  sleeping: boolean,
  log: string[],           // newest first, max 6 entries
  gameBest: number
}
```

## Decay (per minute of elapsed real time)

| stat        | awake | sleeping |
|-------------|-------|----------|
| hunger      | -1.0  | -0.5     |
| happiness   | -0.7  | -0.35    |
| energy      | -0.5  | +4.0     |
| cleanliness | -0.4  | -0.2     |

Elapsed time is capped at 480 minutes per catch-up so a long absence is
recoverable. A 5-second interval re-applies decay and re-renders.

## Evolution

| stage       | age threshold | extra condition |
|-------------|---------------|-----------------|
| Egg         | 0 min         | —               |
| Baby Ghost  | 10 min        | —               |
| Ghost       | 60 min        | —               |
| Poltergeist | 720 min (12h) | average care ≥ 55 |

The evolution bar shows time progress, or care progress for Poltergeist.

## Actions

| action | effect |
|--------|--------|
| Feed   | hunger +18, happiness +3, energy +2, cleanliness −3 |
| Play   | happiness +16, energy −8, hunger −5 |
| Clean  | cleanliness +22, happiness +4 |
| Sleep / Wake | toggles sleeping; wake grants energy +8 |

Every action adds a timestamped diary entry and a floating "+N" label.

## Mini-game — Catch-the-Ghost

- 20-second countdown; a 👻 target spawns at a random arena position every
  700 ms; clicking it scores +1 and adds +2 happiness immediately.
- Best score persists in the save. Actions are disabled while a game runs.

## Presentation

- Dark spooky-cute theme: deep purple background, purple/green accents,
  `Trebuchet MS` system font stack (no webfonts — offline-safe).
- Day/night scene switches on local time (06:00–18:00 = day): sun/moon orb,
  twinkling CSS stars at night.
- Ghost art is hand-drawn inline SVG per stage, with happy / sad / sleeping
  face variants. Sad mode triggers when any stat drops below 25.
- Status line is derived from state (hungry / dirty / tired / lonely /
  glowing / asleep).
- `window.__boogotchi` exposes the live state for automated checks.

## Repo layout

```
index.html                  # the whole app
README.md
LICENSE                     # MIT
.kiro/
  specs/boo-gotchi/
    requirements.md  design.md  tasks.md
  steering/
    product.md  tech.md  structure.md
```
