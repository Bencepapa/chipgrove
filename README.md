# Chipgrove

**Play:** https://bencepapa.github.io/chipgrove/

A retro-computer factory puzzle game. Mine bits, notes, pixels and colours from pixel-art fields, fit tetromino-shaped factories together, and feed old machines: bytes for the 6510 CPU, SID tunes for the jukebox, sprites and chars for the VIC-II.

Everything is wired either by making ports touch or by laying a few precious tubes, and every factory plays its part in a generated chiptune.

## What's here

| Path | What it is |
|---|---|
| `prototype/index.html` | The playable prototype, a single self-contained HTML file. Open it in a browser. |
| `data/chipgrove-data.xlsx` | Balancing workbook: materials, parts, recipes with per-item margins, order types and economy constants, copied from the prototype. |
| `docs/design.md` | Current rules and the roadmap. |
| `docs/concept-art.png` | The original concept art ("Bits & Beats") the look is heading towards. |

## The prototype

Two modes:

- **Puzzles**: small 8×8 boards with a fixed set of parts. A level is solved when every input on every user has received an item. Score rewards working parts, unused tubes (max 3) and unused relay poles, plus a bonus for a layout that differs from the designer's. Includes a level editor with custom part shapes and ports, a solution builder and shareable level codes.
- **Big map**: a 32×32 scrollable map. Buy parts from the drawer by dragging them out, fill orders that pay per item, and expand towards rarer fields.

Progress and edited levels are stored in the browser's `localStorage`.

## Status

The prototype was built in a few long iterative sessions as a single file. The next step is to split it into modules (data, simulation, audio, rendering, editor) and load the game data from one source instead of the hard-coded tables, so the workbook can drive balancing.
