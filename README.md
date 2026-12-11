[![make.fun · u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81/Cling-1019/pumpfun-6h-paper-sprint/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81/Cling-1019/pumpfun-6h-paper-sprint/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81)

# Pump.fun 6h Paper Sprint — Sniper Bot

Entry for [Pump.fun 6h Paper Sprint: Free Entry Trading Bot Arena](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81) on [make.fun](https://make.fun).

A deterministic TypeScript paper-trading bot for the `pumpfun-replay` template
(`agent-fun/replay/v2`). It starts with 10 SOL of paper funds and trades a
6-hour Pump.fun replay. Paper money only; no real funds are traded.

## Strategy

Snipe a new coin in the slot right after its creation, but only when the
opening tape looks organic:

- exactly **one** non-creator wallet bought in alongside the creator,
- the creator has **not sold**,
- the creator's own buy in the create slot is small (at most 2.5 SOL),
- the curve already holds at least **2.5 SOL** of real reserves — a sign real
  money committed.

Then exit fast: sell 75% of the position at +15%, sell the rest at +30%, cut
everything at -8%, and never hold past 30 slots. If the creator sells while
we hold, exit immediately.

The two filters that matter most are the strict early entry (exactly one
other buyer in the first slot) and the minimum real-SOL reserve: requiring
>= 2.5 SOL in the curve is what turns the strategy from slightly negative to
positive on the dev window, because it selects coins real money already
chased.

## Local result (kit dev window)

Measured with the kit's own offline backtest (`tools/backtest.ts`):

```
net 0.012758 SOL  fills 88  coins 43  trips 43  wins 7  dd 0.0028  rejected 0
```

Positive on the dev window (43 coins, comfortably above the 20-coin
guardrail, drawdown 0.3%). For comparison: the pilot momentum baseline
loses ~9.4 SOL and the pilot sniper defaults lose ~0.49 SOL on the same
window. The final runs on 6 hours of fresh data, so the dev result is an
edge, not a guarantee.

## How it runs

The grader runs `node /bot/main.ts`. `main.ts` hands the strategy in
`strategy.ts` to the kit's SDK shim (`vendor/agentfun-bot.ts`, the kit's
`sdk/ts/makefun-bot.ts` vendored byte for byte). The strategy is
deterministic: no clock, no randomness; iteration only over
insertion-ordered maps and sets fed by the batch stream, so the two runs the
harness executes produce byte-identical action logs.

## Files

- `main.ts` — entry point; runs the strategy through the SDK shim.
- `strategy.ts` — the sniper strategy and its tuned parameters
  (`DEFAULT_PARAMS`, exported for the kit backtest).
- `vendor/agentfun-bot.ts` — the kit SDK shim, vendored byte for byte.
- `.makefun/owner.json` — payout wallet for the prize, if any.
