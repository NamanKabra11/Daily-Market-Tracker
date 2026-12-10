# Daily Market Ledger

**A Claude skill that reads the daily business newspaper like an analyst. It turns each edition into a market brief, a sector news heatmap and paper trades on Indian stocks, each one reviewed by four agents.**

> Paper trading for learning. Not investment advice.

**[▶ Try the live demo](https://namankabra11.github.io/Daily-Market-Tracker/)** (fictional sample data)

![Today tab](docs/screenshots/today.png)
![Sector news heatmap](docs/screenshots/sector-heatmap.png)
![Call ledger](docs/screenshots/call-ledger.png)

---

## Why I built it
I wanted to learn how news actually moves stocks. Every morning I give Claude the Business Standard. It writes the brief and proposes trade ideas, and **I** decide Take or Pass, like a fund manager working with an analyst. Every decision is tracked honestly, including the ones I pass on.

## What it does
- 📰 **Daily brief:** headliners, inside-page stories, what is and isn't priced in, a market pulse and a live BTC price.
- 🗺️ **Sector news heatmap:** every sector is scored daily with one fixed rule (reach + impact + durability), to show which themes the news keeps pushing.
- 💡 **Idea sources:** headlines (with a "don't chase gaps" watchlist), sector read-across, block/bulk/insider deals, technical scans and a weekly events calendar.
- 🤖 **4-agent trade panel:** technical, fundamental and news analysts score each idea, and a devil's advocate argues against it. A trade is proposed only if the net score is positive and reward ≥ 1.5× risk.
- 📒 **Honest ledger:** entries at the close, stops and targets judged on closes, a gap rule, expiry, a post-mortem on every closed call, and tracking of passed ideas.

## The dashboard
| Tab | What's on it |
|---|---|
| **Today** | The edition, a trading desk (calls awaiting Take/Pass, calls from this edition, a watchlist with triggers and "Take now"), market pulse, sector impact, upcoming events |
| **Call ledger** | Every call with entry, last price, return and return vs Nifty, filters, and the agent panel per call |
| **Review** | Scorecard, each call vs the Nifty, which kinds of news pay, the interactive sector heatmap, lessons |
| **Deals & scans** | Evening deal scan with day-3 outcomes, technical scan hits |
| **To-do & Reading** | Ideas to build later and a reading list |

## What's in this repo
```
SKILL.md                        the analyst's method
README.md                       this file
assets/
  dashboard.html                the dashboard (starts empty; data lives in the page's own database)
  pdf-lib.min.js                in-browser splitter for large newspaper PDFs
references/
  trade-panel.md                the 4-agent trade panel
  sector-scoring.md             sector list, scoring rule, heatmap
  scheduled-tasks.md            optional automations: closing prices, deal scan,
                                technical scan, events calendar, monthly rules
                                review, paper reader
```

## Install
1. Download this repo as a zip (**Code → Download ZIP**).
2. In Claude, go to **Settings → Capabilities → Skills → Upload skill** and choose the zip.
3. Share a business paper in a Claude (Cowork) chat. Claude asks before creating your ledger.

By default, prices come from the newspaper and free public web sources.

## Rules learned along the way
- Don't chase a stock that has already gapped on the news. Set a trigger and wait.
- A known future flow (like index buying weeks away) is a weak floor for a stock that has already run up.
- Judge breakouts on the close, not the intraday high. News days often open at the top.
- Read nothing into fewer than about 30 closed trades.

---
Built by [Naman Kabra](https://github.com/NamanKabra11) with Claude.
