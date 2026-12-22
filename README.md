# Yahoo Scout Daily — GitHub Replica & Daily Backup

Public, read-only replica of Brent's Yahoo Scout Daily board. The live app is a
Muse full-stack space (`yahoo-scout-daily`) with its own database, actions, and
weekday ~7:30 a.m. PT run. This repo makes the same board visible on GitHub
Pages from the daily backup, without pretending the static page can refresh,
add/remove, or reorder tickers.

- `index.html` — static replica of the artifact board (hero, mood gauge,
  by-the-numbers, Worth-your-attention chips, filters/sort, Watchlist + IRA
  card grids, sparklines, origin badges, View-more metrics/headlines, glow rules)
- `spec.html` — human-readable board spec and rebuild notes
- `data/latest.json` — most recent full board backup; `index.html` renders from it
- `data/backup-YYYY-MM-DD.json` — dated snapshots, committed each weekday after
  the 7:30 a.m. PT run (backup job ~8:05 a.m. PT)

Current lists (2026-12-22, 17 names, saved order):
- Watchlist: CSCO, LMT, T, ANT, VZ, INTC, F, 10Y=F, GLD, IBM, MSFT, AMD, LLY
- IRA: GOOG, TSM, TM, SMCI

Removed Dec 22, 2026 (do not reseed): CLS, AVGO, BRK.B, RTX, JPM, SWVXX,
^VIX, VUSXX, VYCAX. SMCI + INTC stand-downs were lifted by Brent Dec 22, 2026.

Card rules: 6-metric box (market cap, beta, latest-Q revenue with period-end +
YoY in reporting currency, forecasted P/E, analyst target upside, next
earnings); no suggested questions; Worth-your-attention up = green, down = red;
glow at |day move| ≥ 3%, stronger ≥ 5%, 10Y glows on ≥ 10bp yield move.
