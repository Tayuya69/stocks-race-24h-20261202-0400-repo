# Trend Rider — stocks-race-24h-20261202-0400

[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/Tayuya69/stocks-race-24h-20261202-0400-repo/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/Tayuya69/stocks-race-24h-20261202-0400-repo/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)

Entry for the [stocks-race-24h-20261202-0400](https://make.fun/bounty/stocks-race-24h-20261202-0400) bounty on [make.fun](https://make.fun): race a tokenized-stock trading bot live for 24 hours on NVDAx, QQQx, SPYx and TSLAx against USDC.

## Strategy

A per-asset 45-minute trend rider, built from the dev window's own regime
(one-minute moves are mostly noise — a few bps — against a ~42 bps
full-size round trip, so only multi-hour trends pay):

- **Enter** when an asset's close is ≥ 30 bps above its close 45 minutes ago; buy a quarter of equity.
- **Pyramid once** per leg when the 45-minute return reaches +90 bps (never above 50% of equity in one asset).
- **Take profit in thirds**: sell a third at +100 bps over blended cost, another third at +180 bps.
- **Trailing stop**: exit the rest once the position has given back 80 bps from its peak value.
- **Hard stop** at −120 bps, and a 45-minute return of −40 bps or worse also closes the leg.
- **No churn**: after a full exit, re-entry needs the price 60 bps above the exit price.

Everything is integer arithmetic on the protocol's raw units — no clock, no environment reads, no randomness — so two runs on the same data answer identically.

## Layout

- `main.py` — the bot (Python 3.13, standard library only), speaking `agent-fun/bars-replay/v1` via the vendored shim.
- `vendor/makefun_bars.py` — the kit's Python SDK shim, copied byte-for-byte.
- `LICENSE` — MIT.
