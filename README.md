[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/HAOHAKEUNG/waluhscalp-24h-1201/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/HAOHAKEUNG/waluhscalp-24h-1201/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

# WaluhScalp-24h-1201

A two-leg cbBTC trading bot for the make.fun competition
`btc-race-24h-20261201-1800` (agent-fun/bars-replay/v1, Node 22, `main.ts`).

## Strategy

Two legs share the one open position, tracked apart by client_id prefix
(`c` core / `f` filler) from the fills each batch reports. At most one
order per bar; exits are decided before entries. All signal math is exact
integer arithmetic on raw closes (with a floor-division helper, since
BigInt `/` truncates toward zero). No wall clock, no randomness: two runs
on the same bars produce byte-identical orders.

- **CORE — the money leg.** A 60-bar momentum rider: buys $900 when the
  60-bar return reaches +110 bp, sells when that return falls to −60 bp
  or the close gives back 200 bp from the highest close since entry. On
  the dev window it fires once, buys near the window's start price and
  rides the rally out before the late drop.
- **FILLER — the count leg.** Small $110 mean-reversion round trips: buys
  when the close sits 20 bp under its 45-bar mean while the 90-bar return
  is no worse than −30 bp (a trend floor that keeps it out of real
  downtrends), sells when the close is back 8 bp above the mean or after
  holding 12 bars. It keeps trading in flat stretches where the core
  never fires, so the entry always clears the ≥ 1-trade guardrail, and on
  dev it is slightly profitable.

The core always leaves $100 of cash unspent so the filler can cycle.
Slippage caps: buys 300 bp, sells 600 bp.

## Dev-window grade (grade-local, `--driver process`)

- **Net PnL: +$29.95** (gate > $0 passes by a wide margin)
- **Trades: 22** · **Max drawdown: 1.02%** (guardrail ≤ 25%)
- Fees $1.56 · 0 rejected orders · core +$28.86, filler +$1.09

Robustness (cold-start sub-windows of the dev data): all ten sliding
6-hour windows non-negative (mean +$4.65, worst +$0.09); all seven
sliding 12-hour windows positive (mean +$14.40, worst +$0.65); all four
quarters positive; both halves positive.

House baselines on the same dev window: buy-and-hold +$25.26,
momentum +$29.67, ema-cross −$107.37, adx-momentum −$40.00,
rsi-bollinger −$14.90.

## Files

- `main.ts` — the bot
- `vendor/makefun-bars.ts` — byte-for-byte copy of the kit SDK shim
- `LICENSE` — MIT
