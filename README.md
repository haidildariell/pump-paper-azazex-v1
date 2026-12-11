# Flow-Confirmed Momentum, Pace-Governed

Paper-trading bot for the make.fun bounty [Pump.fun Paper Sprint: Free Entry, Six Hours, Top 10 Paid](https://make.fun/bounty/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c).

[![make.fun bounty](https://make.fun/badge/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c.svg)](https://make.fun/bounty/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c)
[![rank](https://make.fun/badge/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c/haidildariell/pump-paper-azazex-v1/rank.svg)](https://make.fun/bounty/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c)
[![reward](https://make.fun/badge/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c/haidildariell/pump-paper-azazex-v1/reward.svg)](https://make.fun/bounty/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c)

Bounty page: https://make.fun/bounty/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c

## Strategy

Orders fill two slots after the decision, so the bot never chases a coin's first print.
It waits for confirmed demand: a real reserve of 8-60 SOL, at least 20 distinct buyers,
a creator who bought at least 0.55 SOL and has not sold, and fresh buy flow inside a
90-slot window. Quality entries are pace-governed by a cooldown and sized up to the
1%-of-real-reserve order cap. A second, tiny-stake sleeve only trades while the entry
pace is behind the rate needed to clear the 20-coin guardrail in a six-hour window.

Exits are value-based: take profit at 1.35x cost, stop loss at 0.875x, a trailing
give-back after a position has moved, a creator-sell exit, a stale-coin exit and a
hard max hold. Refused sell orders are retried with wider slippage. The bot is fully
deterministic: no clock, no randomness, no environment, no network.

## Layout

- `main.ts` - the bot (Node 22, TypeScript as-is)
- `vendor/makefun-bot.ts` - the kit SDK shim, copied per its instructions

Built for make.fun: https://make.fun/bounty/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c
