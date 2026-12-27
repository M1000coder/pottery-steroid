# 🏺 Pottery Steroid

**Clay, glaze and kiln maths before you throw.**

Built for potters and ceramic studios: twelve calculators with real, standard formulas and live results, favourites, copyable summaries and JSON import/export — plus a local **Firing log** board to track the real thing. One file, entirely in your browser: the number you need now, without another account or subscription.

![Pottery Steroid](assets/hero.svg)

## Proof it calculates, not decorates

Every tool is a named formula over the fields you see — no hidden constants, no invented scores. With the starting values:

- Clay per piece: Clay block (kg) = 10, Pieces = 25 → **400.00 g**
- Shrinkage final size: Wet size (cm) = 20, Shrinkage (%) = 12 → **17.60 cm**
- Glaze needed: Surface (cm2) = 600, Coverage (ml/cm2) = 0.08 → **48.00 ml**

The test suite re-runs all 12 formulas, checks each result is finite and moves when its inputs move, and verifies the app has no external requests:

```bash
node tests/test.js
```

## Try it in 30 seconds

Open `index.html`, or use the live page: https://m1000coder.github.io/pottery-steroid/

Pick a tool, type your numbers, read the result. Add entries to the Firing log board; everything is remembered on this device only, and Export JSON backs it up.

## The 12 tools

- **Clay per piece** (g)
- **Shrinkage final size** (cm)
- **Glaze needed** (ml)
- **Kiln firing cost** (€)
- **Cost per piece** (€)
- **Price with margin** (€)
- **Wheel time per piece** (min)
- **Glaze batch scaling** (g)
- **Bisque load capacity** (pieces)
- **Drying days estimate** (days)
- **Recycled clay recovered** (kg)
- **Market stall break-even** (pieces)

## Honest limits

- Planning estimates only: conditions, bodies and gear vary — check local rules, weather and safety guidance, and stop if anything hurts or feels unsafe.
- Local-first means no shared multi-user sync and no automatic reminders; export JSON to back up or move your board.
- Nothing is uploaded: no tracking, works offline after first load.
