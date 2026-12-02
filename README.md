[![Token Radar](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01)
[![Rank](https://make.fun/badge/token-radar-01/YTXOXTY/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01)
[![Reward](https://make.fun/badge/token-radar-01/YTXOXTY/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01)

# Token Launch Radar

A token launch radar that ranks pre-token protocols by implied value and tells you how to farm each one.

`main.ts` (Node 22, standard library only) reads a frozen DefiLlama snapshot, writes a ranked board of 198 protocols (40 watchlist + 158 early) to `board.json`, and builds a static dashboard (no network calls) with search, filters, per-protocol detail and a 7-step farm plan for every row.

Implied value = TVL × category multiple (median mcap/TVL of live-token protocols in the same category) × growth × maturity × chain breadth — derived from the snapshot's own figures, no hand-kept list of names.

Run it: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json>`

Entry for the [token launch radar bounty](https://make.fun/bounty/token-radar-01) on make.fun.
