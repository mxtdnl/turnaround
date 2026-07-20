# The Turnaround Board

Single-player weekly turnaround simulation: you are the incoming CEO of a failing
mid-sized retailer with twelve weeks of cash. One standalone HTML file, no build
step, no backend.

**Play it:** open `index.html` directly (`file://` works) or host it on
GitHub Pages.

Each week you commit two management actions and answer one event on its merits:

- **Events are dilemmas** — every card offers 2–3 responses with different
  trade-offs, some with probabilistic outcomes.
- **Actions have terms** — cost cuts come in three depths, bridge financing in
  clean or covenanted flavours, and asset offers move week to week.
- **Named stakeholders** — the bank, the union rep, and the chair each track
  patience 0–5; run one dry and they act (facility review, strike ballot,
  boardroom row).
- **Fog of war** — true morale and creditor confidence are hidden; you see your
  last *reading*, refreshed by town halls, negotiations, or spending a slot on
  "Take soundings". Stale readings are flagged.

## Debug / calibration surface

Open the browser console:

- `window.__state` — the live serialisable game state
- `window.__trace(n, strategy)` — run `n` seeded games and log the score
  distribution; strategies: `passive`, `sell_all`, `cut_all`, `balanced`
- Seed input on the start screen makes any run reproducible; the end screen's
  **Copy run log** button exports every decision and weekly state as JSON.

## Calibration results (engine as shipped)

- Passive play (no actions, default event responses) reaches Administration in
  weeks 8–9 across seeds 1–20.
- Degenerate strategies underperform the balanced reference script over 20 seeds:
  balanced 33.2 mean score vs cut-everything 26.3 vs sell-everything 0.2 vs
  passive 0. (The scripted reference uses default event responses — a live
  player choosing responses well scores higher.)
- All 16 event cards trigger across a 50-seed sweep; all four endings
  (Administration, Zombie, Solvency, Acquisition) are reachable.
- Grade thresholds (A ≥58, B ≥44, C ≥30, D ≥16) were set from those traces.
