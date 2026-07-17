# The Turnaround Board

Single-player weekly turnaround simulation: you are the incoming CEO of a failing
mid-sized retailer with twelve weeks of cash. One standalone HTML file, no build
step, no backend.

**Play it:** open `turnaround-board.html` directly (`file://` works) or host it on
GitHub Pages.

## Debug / calibration surface

Open the browser console:

- `window.__state` — the live serialisable game state
- `window.__trace(n, strategy)` — run `n` seeded games and log the score
  distribution; strategies: `passive`, `sell_all`, `cut_all`, `balanced`
- Seed input on the start screen makes any run reproducible; the end screen's
  **Copy run log** button exports every decision and weekly state as JSON.

## Calibration results (engine as shipped)

- Passive play (no actions) reaches Administration in weeks 8–9 across seeds 1–20.
- Degenerate strategies underperform the balanced reference script over 20 seeds:
  balanced 33.7 mean score vs cut-everything 25.6 vs sell-everything 3.8 vs passive 0.
- All 16 event cards trigger across a 50-seed sweep; all four endings
  (Administration, Zombie, Solvency, Acquisition) are reachable.
- Grade thresholds (A ≥58, B ≥44, C ≥30, D ≥16) were set from those traces.
