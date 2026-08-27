# DM II + HTA Patient Dashboard

Static, single-file dashboard summarizing patient demographics (age, gender,
residence, diagnosis) from the DM II + HTA clinic records — 494 unique
patients, 1,122 visit records (Jan–Mar 2026).

No build step: `index.html` is fully self-contained (inline CSS/JS, no
external dependencies) and responsive down to mobile widths. Deploy as-is
to any static host.

## Deploy on Vercel

1. Import this repo at [vercel.com/new](https://vercel.com/new)
2. Framework preset: **Other** (no build command needed)
3. Deploy

Data source: `DM II + HTA 01-03.xlsx`. Each patient is counted once, using
their most recent visit record.
