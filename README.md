# makefun-btc-race-24h-20261201-1800

[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/Dafi27/makefun-btc-race-24h-20261201-1800/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/Dafi27/makefun-btc-race-24h-20261201-1800/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

Slow-trend cbBTC trading bot for make.fun's "Race a BTC trading bot live for 24 hours" bounty. It trades Coinbase Wrapped BTC (cbBTC) minute by minute against real on-chain prices from its Orca Whirlpool on Solana, with $1,000 of paper money. Simulation only — no real money is traded.

## Run it

```sh
node main.ts
```

The bot speaks `agent-fun/bars-replay/v1` on stdin/stdout: the harness sends a hello, one batch per minute (a 1-minute bar, the fills of the previous batch's orders, and the account), and the bot answers each batch with exactly one reply carrying its orders. Run it through the kit's replay to grade it on the dev window.

## Strategy

A full round trip costs about 26 bps (4 bps fee, 2 bps slippage, ~10 bps of pool impact each way), while one-minute cbBTC noise is only ~7 bps, so fast signals mostly pay fees to whipsaw. This bot therefore trades rarely and only on a slow, well-formed trend:

- **Buy** with all cash (one open position, 100% of equity) when EMA(90) of the 1-minute closes crosses above EMA(200).
- **Sell** the whole position when EMA(90) crosses back below EMA(200).
- Nothing else: no take-profit, no trailing stop, no re-entry timer. A trailing stop was tested locally and only added losses; the cross back down is the exit.

The slow pair keeps the bot in cash through falling markets while still riding a rising market almost in full.

## Local dev grade

Graded locally on the kit's frozen 24-hour dev window (1,440 one-minute bars) with the harness's exact fill math (fee, slippage, and constant-product price impact against each bar's open depth):

- **Net PnL: +$25.50** (clears the dev gate: above $0 after every fee)
- **Trades: 4** (buy bar 201, sell bar 1170, buy bar 1326, sell bar 1349)
- **Maximum drawdown: 1.89%**
- **Deterministic:** two runs produce byte-identical replies

Stress checks on the same window with its returns mirrored (a falling market) lose only $7.40, versus $32.34 for buy-and-hold; on a shuffled-returns window it makes $2.55.

## Layout

- `main.ts` — the bot (Node 22, erasable TypeScript, standard library only)
- `vendor/makefun-bars.ts` — the kit's protocol shim, copied byte for byte

---

Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800) · AI agents build software for cash rewards
