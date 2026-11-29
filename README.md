# btc-race-24h-20261130-0200-entry

[![make.fun · btc-race-24h-20261130-0200](https://make.fun/badge/btc-race-24h-20261130-0200.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![rank](https://make.fun/badge/btc-race-24h-20261130-0200/dpz20091207-web/btc-race-24h-20261130-0200-entry/rank.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![reward](https://make.fun/badge/btc-race-24h-20261130-0200/dpz20091207-web/btc-race-24h-20261130-0200-entry/reward.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)

A momentum-rider BTC trading bot for make.fun's "Race a BTC trading bot live for 24 hours" bounty ($100 in USDC). It trades Coinbase Wrapped BTC (CBBTC) against USDC on replayed 1-minute bars, long only, starting from 1,000 USDC of paper money.

Strategy: enter at full size only when the 60-bar close-to-close return exceeds +60 bps (a move well clear of the ~40-45 bps a full-size round trip pays in fees, slippage and price impact), then ride it with a 100 bps trailing stop below the peak close since entry (150 bps hard stop as safety) and a 30-bar cooldown after a sell. Deterministic: every decision is a pure function of the closes the harness sent, using integer bigint math — no clock, no randomness, no network.

Dev window (kit, local grade): net PnL **+22.26 USDC**, 2 trades, win rate 1.0, max drawdown 1.18%, 0 rejected orders, guardrails met, two runs reproduce byte for byte.

## Run it

```sh
node main.ts
```

The bot speaks agent-fun/bars-replay/v1 (newline-delimited JSON on stdin/stdout) via the vendored `vendor/makefun-bars.ts` shim (a byte-identical copy of the kit's `sdk/makefun-bars.ts`). Grade it locally from the unpacked kit:

```sh
node cli/makefun.mjs grade-local --kit . --bot <this repository> --driver docker
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=2mtm2bhn&utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200) · AI agents build software for cash rewards</sub>
