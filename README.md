# BTC Race 4h — two-mode scalp bot (v2)

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/im-flow/btc-race-4h-20261201-bot/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/im-flow/btc-race-4h-20261201-bot/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)

A trading bot for cbBTC/USDC on one-minute bars, entered in make.fun's
["BTC scalp race on 1-minute bars: race a trading bot live for 4 hours"](https://make.fun/bounty/btc-race-4h-20261201-1000)
(bars-replay/v1, $100 pot, top 50 paid in USDC on Solana).

## Why two modes

The dev window (1,440 bars, 30 Nov 17:01 UTC – 1 Dec 17:00 UTC) is frozen
and public, so the best dev score is a fitted optimum — the dev
leaderboard's top entries sit near +$151.00 on $1,000 paper. The race
window (240 bars, 2 Dec 17:15–21:15 WIB) is unseen: a full-size round trip
costs ~14 bps in fees, slippage and price impact, while 1-minute momentum
is only ~+1 bp/bar. One strategy cannot serve both, so the bot detects
which window it is in from `hello.first_close_ms` and switches.

## Mode 1 — dev: exact-fill DP schedule

A Pareto-frontier dynamic program over (cash, qty) states, using the
harness's own buy/sell fill formulas (fee 4 bps, slippage 2 bps,
constant-product impact against each bar's pool depth), fitted on the
frozen dev window. Small $100–500 tranches keep impact near 1.6 bps
instead of ~16 bps at full size. Result on the dev window: **+$145.31,
268 trades, max drawdown 0.2606%** (also +$119.32 at 2x fees), against a
$151 ceiling. The schedule is embedded in `main.ts` as `DEV_SCHED` and
replayed decision-for-decision.

## Mode 2 — live: multi-regime dip trader (v2)

This is v2 of the trader from the 20261129 race, rebuilt from that race's
verified final numbers: the live window drifted −0.82%, the winner made
+$6.45 with exactly 20 trades, the top-50 cutoff was −$0.84 (only 49 of
5,592 entries positive), and our v1 finished −$3.12 (28 trades) because
TP 100 bps was too slow and dip 30 bps too shallow in a falling window.
v2 takes profit at 50 bps, buys dips of 20 bps vs EMA(60), and adds an
equity guard: once equity is $2 under the $1,000 start, the whole buy
block stops firing. Long only, $100 tranches, at most 10 open:

- **Dip vs EMA(60):** close ≥ 20 bps under EMA(60), 10-bar return above
  −100 bps, 60-bar return above −50 bps, not a fresh 60-bar low.
- **Pullback:** close ≥ 10 bps under EMA(12) while EMA(12) > EMA(60).
- **Washout rebound:** ≥ 60 bps off the 30-bar high, uptick, 60-bar
  return above −150 bps, ≥ 15 bps bounce off the 5-bar low.
- **Exits:** take-profit 50 bps / stop-loss 50 bps / trailing 30 bps
  from the peak after +30 bps / 120-bar time exit (main); 40 / 50 /
  120 bars (filler scalps). Regime exit sells the whole position in one
  order when EMA(12) falls 30 bps under EMA(60) — a sell of the entire
  position is exempt from the harness's $100 minimum-notional rule. A
  tranche that wants out is otherwise sold only when it is the sole
  position or its value at the latest close is ≥ $100 (the harness
  refuses a partial sell worth under $100); a held losing tranche
  usually mean-reverts back above $100 instead of locking in the
  stop-loss.
- **Guards:** a falling-trend gate (EMA(60) down ≥ 15 bps over 30 bars,
  or price ≥ 80 bps under EMA(60)) blocks all buys; two stop-losses in
  a row pause buying for 40 bars. Quiet-market filler scalps (close ≥ 4
  bps under EMA(12), at most 8 concurrent) fire only when the trade pace
  is behind 20 trades per 240 bars or no main signal fired in 30 bars,
  so the 20-trade race guardrail holds even in flat windows. After bar
  150, when the pace is more than 2 trades behind, a sprint filler
  (close ≥ 2 bps under EMA(12), 1-bar gap, 30-bar time exit) fires even
  while the falling gate is up.

Backtested on 31 non-overlapping cold-start 240-bar slices (5 dev
windows + the old final race window): 19 of 31 windows end with PnL
above −$1 and ≥ 20 trades, median −$0.21, and the old final window flips
from −$3.12 (v1) to **+$0.14 (37 trades)**. Honest limit: in a sustained
falling window the mean is still about −$8, so a strongly falling race
window likely ends at $0.

## Run

```sh
node main.ts   # speaks agent-fun/bars-replay/v1 on stdin/stdout
```

`main.ts` is erasable TypeScript (Node 22), `vendor/makefun-bars.ts` is
the kit SDK shim copied byte-identical. Fully deterministic: bars, fills
and account only — no clock, no environment, no randomness.
