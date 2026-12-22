# Yahoo Scout Daily — Spec & Daily Backup

Portable record of Brent's Yahoo Scout Daily board. The live app is a Muse
full-stack space (`yahoo-scout-daily`) with its own database, actions, and a
weekday ~7:30 a.m. PT cron; this repo holds the spec and a daily backup of
board state so the board is reproducible outside Muse.

- `index.html` — human-readable spec (lists, card metrics, glow rules, rebuild notes)
- `data/latest.json` — most recent board state
- `data/backup-YYYY-MM-DD.json` — dated snapshots, committed each weekday after the run

Current lists (2026-12-22, 17 names):
- Watchlist: ANT, 10Y=F, IBM, CSCO, LMT, T, VZ, F, GLD, MSFT, AMD, LLY, INTC
- IRA: TSM, GOOG, TM, SMCI
