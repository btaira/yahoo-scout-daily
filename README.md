# Yahoo Scout Daily — GitHub Replica & Latest Board Copy

Public, read-only replica of Brent's Yahoo Scout Daily board. The live app is a
Muse full-stack space (`yahoo-scout-daily`) with its own database, actions, and
weekday ~7:30 a.m. PT run. Every time the Scout is run, the latest copy of the
board is posted here, so this repo makes the same board visible on GitHub
Pages without pretending the static page can refresh, add/remove, or reorder
tickers. The hero is the artifact's own illustration (`hero.webp`), embedded in
`index.html` as a base64 data URI because the GitHub snapshot push carries
UTF-8 files only.

- `index.html` — static replica of the artifact board (hero, mood gauge,
  by-the-numbers, Worth-your-attention chips, filters/sort, Watchlist + IRA
  card grids, sparklines, origin badges, View-more metrics/headlines, glow rules)
- `spec.html` — human-readable board spec and rebuild notes
- `data/latest.json` — latest full board copy, posted after every Scout run;
  `index.html` renders from it
- `data/backup-YYYY-MM-DD.json` — dated snapshot for that day (the day's latest
  run wins); a weekday ~8:05 a.m. PT job only reconciles if a post was missed

Current lists (2026-12-23, 18 names, saved order):
- Watchlist: CSCO, LMT, T, ANT, VZ, INTC, F, 10Y=F, GLD, IBM, MSFT, AMD, LLY, SPCX
- IRA: GOOG, TSM, TM, SMCI

Removed Dec 22, 2026 (do not reseed): CLS, AVGO, BRK.B, RTX, JPM, SWVXX,
^VIX, VUSXX, VYCAX. SMCI + INTC stand-downs were lifted by Brent Dec 22, 2026.

Card rules: 6-metric box (market cap, beta, latest-Q revenue with period-end +
YoY in reporting currency, forecasted P/E, analyst target upside, next
earnings); no suggested questions; Worth-your-attention up = green, down = red;
glow at |day move| ≥ 3%, stronger ≥ 5%, 10Y glows on ≥ 10bp yield move.

## Versions

The row at the top of the page shows the version, the date of the board data, and the next refresh. Its text is in `index.html`, so an old cached script cannot leave it empty. Update the version there and in the footer on every change.

- **Minor (v1.0 → v1.1):** a content refresh, a fix, or a small change.
- **Major (v1.x → v2.0):** a redesign, or a section added or removed.

The [commit history](https://github.com/btaira/yahoo-scout-daily/commits/main/) is the changelog: one commit per version, titled `v1.1: what changed`. The header links to all sites and to this repository, and its Light / Dark / Auto choice is shared by every btaira.github.io page.
