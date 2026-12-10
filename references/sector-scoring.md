# Sector news scores and the heatmap

Every edition scores each sector its stories materially affect, using one fixed rule so scores are comparable across days.

## Fixed sector list
Banks, NBFCs, IT, Pharma, Hospitals, Autos, Metals & Mining, Oil & Gas, Power, Cement, FMCG, Paints, Defence, Chemicals, Realty, Capital goods, Aviation, Alcobev, Insurance, Telecom.

- NBFCs include gold-loan lenders, vehicle/housing financiers, brokers, AMCs and exchanges.
- Metals & Mining includes steel, steel tubes, aluminium and coal.
- Oil & Gas includes oil marketers, refiners and upstream producers.
- Chemicals includes fertilisers and agrochemicals.
- Capital goods includes engineering, infrastructure contractors, power equipment, railway equipment, solar modules and electronics manufacturing.
- FMCG includes food, packaged goods and consumer retail.

## Scoring rule
Add three parts, cap the total at 1.0, then give it a sign (+ if the news helps the sector, − if it hurts):

| Part | 0.1 | 0.2 | 0.3 |
|---|---|---|---|
| Reach | one company | a few companies | the whole sector |
| Impact | sentiment only | short-term earnings | lasting earnings change |
| Durability | weeks (days = 0) | months or more | — |

Examples: a one-day sector-wide sell-off = 0.3 + 0.1 + 0 = −0.4. A policy that permanently changes sector economics = 0.3 + 0.3 + 0.2 = up to ±0.8.

- Score only sectors with material news that day; a sector with no news gets no score (not 0).
- If a sector has helping and hurting stories the same day, score the net effect from the dominant story and mention both.
- Skip trivial mentions, single unlisted companies and opinion pieces.

## Where it is stored
On each `days/<date>` document:
- `sectors: [{name, score}]` — short labels for the Today tab.
- `sectorScores: [{sector, score, reach, impact, dur, head}]` — `sector` must be one of the fixed names; `head` is a reason of up to 120 characters naming the story.

## The heatmap (Review tab)
The dashboard reads every edition's `sectorScores` (falling back to keyword-matching `sectors` labels for old editions) and draws a sector × edition heatmap with: period filter, daily/weekly squares, sort (A–Z, most positive, most negative, my positions first), show-numbers and hide-quiet-sectors toggles, markers for calls taken (won / lost / open), position tags, streak flags (5+ editions on one side), and a detail panel per sector (line chart, stories behind recent scores, the user's calls in that sector with the sector score on the day taken).
