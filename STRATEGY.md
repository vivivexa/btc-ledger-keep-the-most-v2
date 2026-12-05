# Strategy — BTC Ledger bot v2

The bot trades ETH, SOL and RAY against BTC on 15-minute candles,
starting with 1 BTC of paper money. Every filled trade pays 0.3%,
every order is at least 20% of total holdings, and the score is
final BTC multiplied by one minus the worst drawdown of the equity
curve. The final window is recorded after entries close, so the bot
cannot know it: everything below is causal, using only candles seen
so far.

## What decides the prize

Final BTC times (1 − worst drawdown), ranked over one unseen
72-hour window. Two consequences shape the whole design:

- Drawdown is taxed twice: it lowers final BTC and multiplies what
  remains. A failed 85% trade stopped at −3% costs about 2.6% of
  equity; the same failure probed at 35% and stopped at −2% costs
  about 0.7%.
- Most 72-hour windows see alts lose to BTC (53% of 477 historical
  windows). Sitting in BTC scores ≈0.998 there and beats almost
  every active bot; the windows that pay are the minority where a
  relative trend runs hard, and they pay for riding it, not for
  scalping it.

## Decision rules

State is rebuilt candle by candle. The bot mirrors the harness
engine's integer accounting (pBTC, BigInt) so its view of equity,
fills and fees matches the grader exactly: orders decided on a
candle fill at the next candle's open, in decision order, and an
order whose asset has no next candle is dropped.

**Ranking.** Assets are ranked by 96-candle (24h) momentum against
BTC (48-candle before 96 exist). Only the leader can be bought, and
only one position is held at a time.

**Entry.** No entries before 96 candles exist. The leader is bought
when all of these hold:

- 96-candle momentum ≥ +5%, scaled up by a gate multiplier (×1.3
  after step 260, and +25% per earlier failed probe, capped at ×2);
- the close makes a fresh 48-candle high;
- 16-candle momentum is not below −0.2%;
- after a previous exit in the same asset, price has reclaimed the
  exit peak (or momentum is exceptional, ≥ +5% — the same bar).

At the +5% gate the entry is taken at 88% of total holdings
directly. (The code also carries a 35% probe stage that scales to
~95% after +0.6% on a fresh 24-candle high and adds a final slice
past +4%; at the shipped gate the direct entry is what fires.)

**Exits.** A full position rides behind a trailing stop 7% behind
the peak close, tightening as profit grows
(`max(2.8%, 7% − 0.45 × unrealised gain)` once up 3%). It also
leaves on a −2.5% hard stop from average entry, on 24h momentum
collapsing below −1% (not after step 272, where riding to the
closing sale is cheaper), or on rotation to a leader stronger by
more than 4 points while its own momentum has faded below +0.5%
(not after step 235). Exits impose a 6-step cooldown.

**Equity lock.** Once equity has peaked above 1.05 BTC, a 1%
give-back from the peak flattens everything, cools off for 20
steps, and restarts the peak cycle — banking the multiplier the
score applies to the final BTC.

**One-trade bar.** If nothing has traded by step 250, the bot buys
20% of ETH and sells two steps later, so the entry always has a
filled trade of its own.

## Evidence

Parameters were selected with paired backtests on an exact replica
of the harness engine (validated: the replica reproduces the
official practice grade of the previous version to the pBTC),
over 477 disjoint 72-hour windows of ETH/SOL/RAY against BTC
(Binance 15-minute candles, 2023–2026), plus 2,862 overlapping
windows as a robustness check. The truth metric is the official
score; the selection gate against v1 was a regime top-3 proxy
(score ≥ 1.03 in strong-up windows, ≥ 1.01 in mild-up, ≥ 0.995 in
down windows), the down-regime median, and the drawdown tail.

| Metric (477 disjoint windows) | v1 | v2 |
|---|---|---|
| Regime top-3 proxy | 0.306 | 0.413 |
| Down-regime median score | 0.9946 | 0.9971 |
| Drawdown p90 / p95 / max | 5.53% / 6.89% / 11.89% | 5.26% / 6.27% / 10.87% |
| Practice-window score | 0.9810 | 1.0132 |

On overlapping windows the proxy is 0.415 for v2 against 0.299 for
v1, and 0.473 against 0.372 on the 2026 subset. The practice score
is reported for completeness only — it does not count toward
places, and no parameter was fitted to it.

What changed versus v1, and why: v1's +3.5% gate captured almost
nothing in strong-up windows (8.5% top-3 proxy there) because its
1.8% locked trail shook winners out and churned re-entries. v2
raises the gate to +5% (fewer, stronger trends), enters at 88%
immediately, rides behind the wide dynamic trail, and blocks
churn with the exit-peak rule and the failed-probe gate
escalation. The result keeps v1's down-regime protection while
converting more of the windows that pay.
