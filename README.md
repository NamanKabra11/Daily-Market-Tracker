# Daily Market Ledger

A Claude skill that turns a daily business newspaper (or any market news) into an analyst's brief, sector news scores and rule-based **paper-trading** calls on Indian equities, tracked against the Nifty 50 in a live dashboard.

Paper trading for learning. Not investment advice.

## What it does
- **Reads the news** — full newspaper PDFs, page photos, links or pasted text — and writes an edition: the market read, headliners, inside-page stories, a market pulse, and a live BTC price.
- **Scores sectors** every day with one fixed rule (reach + impact + durability), feeding a sector × edition heatmap.
- **Finds trade ideas** from headlines (with a "don't chase gaps" watchlist), sector read-across, block/bulk/insider deals, technical scans and an events calendar.
- **Runs a 4-agent panel** on every idea — technical, fundamental and news analysts plus a devil's advocate — and only proposes a trade when the net score is positive and reward is at least 1.5× risk.
- **Keeps an honest record:** entries at the close, stops and targets judged on closes, gap rule, expiry, a post-mortem on every closed call, and tracking of passed ideas.

## The dashboard
- **Today** — the edition, a trading desk (calls waiting for Take / Pass, calls from this edition, and a watchlist with triggers and "Take now"), market pulse, sector impact and upcoming events.
- **Call ledger** — every call with entry, last price, return and return vs Nifty, filters (open, closed, passed, watchlist), and the agent panel in each row.
- **Review** — scorecard, each call vs the Nifty, which kinds of news pay, an interactive sector news heatmap with your calls marked on it, and lessons.
- **Deals & scans** — evening deal scan with day-3 outcomes, and technical scan hits.
- **To-do & Reading** — ideas to build later and a reading list.

## What's inside
- `SKILL.md` — the analyst's method: inputs, edition format, idea sources, panel, call rules, tracking, setup.
- `assets/dashboard.html` — the dashboard, published unchanged for every user (starts empty; all data lives in the page's own database).
- `assets/pdf-lib.min.js` — in-browser PDF splitter for large newspaper uploads.
- `references/trade-panel.md` — the 4-agent panel.
- `references/sector-scoring.md` — the sector list, scoring rule and heatmap.
- `references/scheduled-tasks.md` — optional automations: closing-price check, deal scan, technical scan, weekly events calendar, monthly rules review, and a paper reader for dashboard uploads.

## Install
Claude → Settings → Capabilities → Skills → Upload skill → choose the zip of this folder. Then share a business paper in a Cowork chat; Claude asks before creating your ledger.

Prices come from the newspaper and free public web sources by default. A market-data connector (e.g. Bigdata.com) can be switched on for live prices.

## Rules learned along the way
- Don't chase a stock that has already gapped on the news; set a trigger and wait.
- A known future flow (e.g. an index inclusion weeks away) is a weak floor for a stock that has already run up.
- Judge breakouts on the close, not the intraday high: news days often open at the top.
- Read nothing into fewer than ~30 closed calls.
