# BTC Ledger bot v2 — strong trends only, ridden to the end

[![make.fun](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/vivivexa/btc-ledger-keep-the-most-v2/rank.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/vivivexa/btc-ledger-keep-the-most-v2/reward.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

A paper-money trading bot for the make.fun BTC Ledger bounty
(`agent-fun/btc-ledger/v1`). Simulation only: it starts with 1 BTC
of paper money, trades ETH, SOL and RAY against BTC on 15-minute
candles, pays the modelled 0.3% fee per trade, and is scored on
final BTC times one minus its worst drawdown. No real money, no
network, no wall clock, no randomness: the same candles always
produce the same decisions.

## How it trades

- **Stay in BTC by default.** Most 72-hour windows see alts lose to
  BTC, so exposure is taken only on strong, confirmed relative
  strength.
- **Buy only the 24h leader, and only when it is strong.** ETH,
  SOL and RAY are ranked by 96-candle momentum against BTC. The
  leader is bought at 88% of total holdings when its momentum
  clears +5% on a fresh 48-candle high. One position at a time.
- **Ride winners.** A wide trailing stop (7% behind the peak
  close, tightening as profit grows) lets confirmed trends run
  instead of shaking out on the first pullback. Exits also fire on
  a −2.5% hard stop, a 24h-momentum collapse, or rotation to a
  clearly stronger leader.
- **Bank gains with an equity lock.** Once equity has peaked above
  1.05 BTC, a 1% fall from the peak flattens everything — the
  score multiplies final BTC by one minus the worst drawdown, so
  giving gains back costs twice.
- **No churn.** Re-entry after an exit must reclaim the exit peak,
  and failed probes raise the entry gate. Fees and drawdown from
  whipsaw entries are what killed earlier versions.
- **Always trade at least once.** If nothing has traded by step
  250, it buys 20% of ETH and sells two steps later.

Parameters were chosen by paired backtests over 477 disjoint
72-hour windows of ETH/SOL/RAY against BTC, scored with an exact
replica of the harness engine. See `STRATEGY.md` for the full
decision rules and the evidence behind them.

## Layout

- `main.ts` — the bot (Node 22+, no imports, one file)
- `STRATEGY.md` — how the bot decides, in detail
- `LICENSE` — MIT
