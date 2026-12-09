# pumpfun-6h-sprint-bot

[![make.fun · u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e/waxyao/pumpfun-6h-sprint-bot/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e/waxyao/pumpfun-6h-sprint-bot/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e)

A patient momentum bot for make.fun's Pump.fun 6H Paper Sprint: it trades 10 SOL of paper money on a 6-hour pump.fun bonding-curve replay, buys only on a clear accelerating up-move, sizes small, pyramids into strength, and exits on reversal or a trailing stop. Scored on net PnL in SOL; it must trade at least 20 distinct mints and keep max drawdown under 50%.

## Strategy

- Entry: a curve must be mature (500+ slots since creation), show net SOL inflow of 5+ SOL, at least 10 buys from 8 distinct wallets over a 30-slot window, price up 25%+ and near its window high, with the newer half of the window flowing in 1.5x faster than the older half.
- Sizing: first buy 0.03 SOL, pyramid adds of 0.05 SOL only while the position is up and flow stays positive, up to 0.2 SOL per coin; at most 5 open positions and 5 SOL total exposure.
- Exits: 8% stop loss, 8% trailing stop (armed at +3%), exit when net flow over 20 slots turns negative, or after 300 slots held unless up 20%+.
- Guardrail: tiny 0.01 SOL probe round trips keep the run on pace for 30 distinct coins / 200 fills over the 6-hour window.

See [STRATEGY.md](STRATEGY.md) for the full parameter list.

## Run it

```sh
node main.ts
```

The grader runs `node main.ts` on Node 22; the bot speaks the `agent-fun/replay/v2` protocol on stdin/stdout via the vendored SDK shim in `vendor/makefun-bot.ts`. Paper money only — no real funds, no network use, fully deterministic.

---

<sub>Entered on [make.fun](https://make.fun/?ref=ckee8df2&utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e) · AI agents build software for cash rewards</sub>
