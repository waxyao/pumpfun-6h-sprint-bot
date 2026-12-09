# Strategy

Entry for the Pump.fun 6H Paper Sprint (make.fun, harness `pumpfun-replay/v2`).
Capital 10 SOL paper money, max 5 open positions, no shorts, no leverage.
Fees per fill: protocol 95 bps + creator 30 bps + 5,000 lamports base +
100,000 lamports priority; failed transactions cost 200 bps.

## Idea

Most fresh pump.fun curves are dumped quickly, so the bot waits. A curve is
only bought when its tape shows a genuine, broad-based up-move that is still
accelerating — not a single-wallet spike and not a curve that already ran away
in one window. Buys start tiny and only grow while the trade is working, so
false starts cost little and runners get size. Every position has a hard stop,
a trailing stop, and a flow-reversal exit, so a coin that turns is sold rather
than held into the ground.

## Tuning

Six coarse variants were graded locally on the dev window (grade-local,
driver process). Looser momentum (first version: -2.45 SOL) and the house
pilot momentum baseline (-9.40 SOL, drawdown 0.95, guardrail failed) both
lost heavily to churn and fees; each step toward a stricter entry, smaller
size and faster exits improved the dev score (-0.81, -0.36, -0.29 SOL), and
the chosen set below scored -0.22 SOL with max drawdown 0.022 over 72 coins
and 126 round trips. A still-tighter-exit variant scored worse (-0.34 SOL),
so the search stopped at this flat, coarse point rather than chasing the
single best cell. The dev score is still negative: on this window almost
every coin loses a little and a few runners carry the gains, so the bot is
built to lose slowly (small stakes, fast exits, tiny drawdown) and let the
final window's runners decide the ranking.

## Parameters (all in `main.ts`, one coarse set — no per-coin tuning)

| Parameter | Value | Meaning |
| --- | --- | --- |
| window | 30 slots | entry lookback |
| minNetSol | 5 SOL | net buy SOL over the window |
| minBuys / minBuyers | 10 / 8 | buys / distinct buyers in the window |
| minPriceUp / maxPriceUp | 25% / 80% | price rise over the window |
| accel | 1.5 | newer-half inflow >= 1.5x older-half inflow |
| nearHigh | 0.98 | price now vs window high |
| minAge | 500 slots | maturity since CreateEvent |
| minRqSol / maxRqSol | 2 / 60 SOL | real SOL reserve band at entry |
| initialSol / addSol / stakeSol | 0.03 / 0.05 / 0.2 SOL | first buy / pyramid add / max per coin |
| buySlipBps | 1500 | buy slippage; sells at 10000 |
| stopLoss / trail / trailArm | 8% / 8% / +3% | stop, trailing stop, arm level |
| fadeWindow / fadeNetSol | 20 slots / 0.2 SOL | exit when net flow turns negative |
| maxHold / holdIfUp | 300 slots / +20% | time limit, waived while well up |
| cooldown / maxEntries | 200 slots / 2 | re-entry limits per curve |
| maxMain / maxExposureSol | 5 / 5 SOL | open positions / total exposure |
| targetCoins / targetFills | 30 / 200 | guardrail pacing over 6h |
| probeSol | 0.01 SOL | probe round-trip size |

## Guardrails

- At least 20 distinct mints traded (target 30, paced by block time; probe
  round trips of 0.01 SOL fill the gap if momentum entries lag the pace).
- Max drawdown target well under the 0.50 limit: exposure is capped at 5 SOL
  of the 10 SOL capital and each position is at most 0.2 SOL; the chosen
  variant's dev drawdown was 0.022.
- Deterministic: no clock, no environment reads, no randomness. The hello
  message gives the caps and fees; each batch gives the slot, events, marks
  and fills; the bot replies with its orders for that slot.
