# Structure steering — Boo-gotchi

```
boo-gotchi/
├── index.html                  # the entire app (markup + CSS + JS)
├── README.md                   # what it is, how to play, hackathon entry
├── LICENSE                     # MIT
└── .kiro/                      # Kiro spec-driven development artifacts
    ├── specs/boo-gotchi/
    │   ├── requirements.md     # user stories + acceptance criteria
    │   ├── design.md           # state model, decay, evolution, UI
    │   └── tasks.md            # build checklist
    └── steering/
        ├── product.md          # vision + principles
        ├── tech.md             # stack + constraints
        └── structure.md        # this file
```

Rules:
- `/.kiro` stays visible at the repo root — never add it to `.gitignore`
  (Kiroween rules require it for judging).
- Keep the app in one file so GitHub Pages serves it with zero config.
- Screenshots and local verification artifacts live outside the repo, in the
  builder's workspace folder, not in git.
