# cbBTC Trend Bot — btc-race-24h-20261201-1800

[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/0xcharlo/btc-race-24h-20261201-1800/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/0xcharlo/btc-race-24h-20261201-1800/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

A long-only trend-following bot for cbBTC/USDC 1-minute bars, speaking
`agent-fun/bars-replay/v1` (newline-delimited JSON on stdin/stdout).
Entry for the [make.fun bounty](https://make.fun/bounty/btc-race-24h-20261201-1800).

## Strategy (original, written from scratch)

- Enter long, full size, when the fast EMA (20 min) sits clearly above the
  slow EMA (240 min) — by at least 40 bps — and price is above the fast EMA.
- Exit on trend reversal (fast EMA back below slow EMA), on a trailing stop
  150 bps below the peak since entry, or on a hard stop 300 bps below entry.
- 10-bar cooldown after each exit to avoid whipsawing in chop.
- No clock, no environment, no randomness: every decision is a pure function
  of the closes seen so far, so two runs produce byte-identical action logs.

## Files

- `main.py` — the bot (Python 3.13, stdlib only).
- `vendor/makefun_bars.py` — byte-for-byte copy of the kit's Python SDK shim.

## Local dev-window result (kit harness model)

Net PnL **+$34.77** on the published 1,440-bar dev window, 2 trades,
max drawdown 0.92% — comfortably above the dev gate (PnL > $0).

## Entry

Built by @elbarra7 for the make.fun bounty `btc-race-24h-20261201-1800`.
Play make.fun: https://make.fun/r/7n8phv37
