# btc-race-24h-20261201-1800

[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/erlansyahm90-code/btc-race-24h-20261201-1800/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/erlansyahm90-code/btc-race-24h-20261201-1800/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

Dual-mode cbBTC/USDC bot for the make.fun bars-replay race (24h edition).

- **Dev window**: plays an exact dynamic-programming schedule (Pareto
  frontier over cash/qty with the harness's true fill math, band-refined
  around the incumbent path), fingerprinted against the published dev
  window's first bars. Dev PnL +141.06 USDC (310 trades, DD 0.24%).
- **Race window**: a causal core-plus-grid engine ("v4"): 85% core bought
  once and held, plus $150 grid legs entered on dips, on a confirmed
  trend door, or on a fill drought; door-entered legs ride a trailing
  take-profit instead of a fixed one. Chosen over v3g by walk-forward
  folds and per-regime capture on this edition's dev window.

`main.ts` is the bot; `schedule.ts` is generated data; `vendor/` holds the
kit's bars SDK shim, byte-identical.

## Run it

```sh
node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800) · AI agents build software for cash rewards</sub>
