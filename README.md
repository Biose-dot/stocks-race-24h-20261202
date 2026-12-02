[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/Biose-dot/stocks-race-24h-20261202/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/Biose-dot/stocks-race-24h-20261202/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400)

# Trend Rider Stocks — NVDAX / QQQX / SPYX / TSLAX trading bot

Entry for the make.fun bounty [Race a tokenized stock trading bot live for 24 hours](https://make.fun/c/stocks-race-24h-20261202-0400).

Node 22, `node /bot/main.ts`, stdlib only + the vendored kit SDK shim (`vendor/makefun-bars.ts`, byte-for-byte copy of the kit SDK, excluded from authorship). The bot speaks `agent-fun/bars-replay/v1` (hello / batch / done over NDJSON) through the shim.

## Strategy

Long-only, one position per asset, $1,000 paper USDC on 1-minute xStocks bars (NVDAX, QQQX, SPYX, TSLAX). A full-size round trip costs ~42 bps (10 bps fee + 5 bps slippage + ~6 bps impact each way), while QQQX/SPYX move only ~0.4–0.7 bps per minute on average — so the bot is deliberately selective.

- **Core (half equity per asset) — the profit engine.** Buy when EMA24 clears EMA48 by ≥ 8 bps, the close breaks the Donchian high of the previous 60 bars, 30-bar momentum is positive, and the market is actually moving (20-bar mean |1-bar return| ≥ 2 bps). Exit **only** via a 110 bps trailing stop off the peak close since entry — no EMA-cross exit, no trend-break exit, so real trends are ridden instead of chopped.
- **Dip (6.25% equity, flat only).** Buy a deep dip of ≥ 35 bps under EMA12 while the last 12 bars are quiet (range ≤ 200 bps). Exit on +40 bps, −60 bps, or after 6 bars. The dip layer is roughly PnL-neutral; it keeps the trade count comfortably above the 20-trade race guardrail (dev: 29 trades with it, 9 without).
- No entries in the last 10 bars of the window (they would only pay fees at the final flatten).

## Tuning

Constants were swept in a local simulator replicating the kit fill model, then verified with the kit's own `grade-local`. Findings: core weight 50% beats 25%/33% on every variant; trail 100–110 bps and dip 30–45 bps form a flat plateau (+$17.1 to +$17.7, 21–41 trades), so the chosen point (110 / 35) sits in the middle of it; extra filters (60-bar momentum ≥ 60 bps, EMA separation 12 bps, Donchian 120) each helped alone but hurt jointly and were removed.

## Local grades (kit `grade-local`, process driver)

| window | net PnL | trades | max DD |
| --- | --- | --- | --- |
| dev window (1,440 bars) | **+$17.64** | 29 | **1.31%** |

For comparison, every active house baseline loses on the same dev window (momentum −$36.40, ema-cross −$64.77, rsi-bollinger −$31.87, adx-momentum −$54.51); only buy-and-hold is positive (+$1.96, 4 trades, below the 20-trade guardrail).

Verify with:

```
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process
```

## Determinism

Float64 indicators only, EMAs seeded from the mean of their first `span` closes; no wall clock, no env, no `Math.random`. Two runs on the same window produce byte-identical action logs (the grader runs the bot twice and compares).
