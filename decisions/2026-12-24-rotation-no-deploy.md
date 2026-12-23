# Decision Record: Position Rotation for the Hyperliquid Bot (NO-DEPLOY)

**Date:** 2026-12-24 (all times KST)
**Decision:** Do not deploy position rotation. Keep the live v17.2c bot unchanged.
**Decided by:** Control Tower, based on the Coin Team Lead's out-of-sample test. Reported to the CEO at 06:20.

## Context

At 06:10 the CEO asked whether the Hyperliquid bot would close a position it already held and switch into another coin if that coin looked more profitable.

Control Tower checked the live code. The bot did not do this. It exited only through its stop-loss, break-even stop, trailing stop, time stop, or maximum holding time. When both of its position slots were full, a better new signal was simply skipped.

At 06:11 Control Tower asked the Coin Team Lead to build a rotation candidate (v17.3) and test it honestly before any live change. The requirements were:
- When the slots are full, rotate only if a new candidate's expected return beats the weakest held position's remaining expected return by more than round-trip costs plus a safety margin. This applies to both longs and shorts.
- Add anti-churn guards: a minimum holding time, at most one rotation per cycle, and a cooldown before re-entering a coin that was just rotated out. Require a higher bar for profitable positions already protected by a break-even stop.
- Route every rotation exit and entry through the fill-safety paths added after that morning's fill-bug incident.
- Report the result as-is, even if rotation does not improve net return.

## Method

- The candidate's parameters were fixed in advance. No grid search or after-the-fact tuning was done on the out-of-sample period.
- Both variants used the same data, the same 60/40 in-sample/out-of-sample split, the same position sizing, and the same cost model, including actual funding.
- **In-sample:** 2026-11-03 to 2026-12-03 (about 30 days)
- **Out-of-sample (OOS):** 2026-12-03 to 2026-12-23 (about 20 days)
- Work was done offline on the analysis machine at 0 KRW cost. The live bot and its host were not changed.

## Results

| Period | Rotation | Net return | Max drawdown | Profit factor | Trades | Rotations |
|---|---|---:|---:|---:|---:|---:|
| In-sample | Off | +23.92% | 7.42% | 2.02 | 37 | 0 |
| In-sample | On | +32.98% | 7.42% | 2.66 | 36 | 1 |
| **OOS** | **Off** | **+47.14%** | **6.74%** | **2.35** | 55 | 0 |
| **OOS** | **On** | **+25.42%** | **11.19%** | **1.71** | 62 | 4 |

Robustness checks on the OOS period pointed the same way:
- With higher round-trip costs, rotation lowered net return by 23.05 percentage points.
- With one large coin excluded, rotation lowered net return by 21.95 percentage points.
- The estimated probability of hitting the kill-switch drawdown rose from 4.62% to 6.35%.

## Why rotation lost

- **In-sample improvement was a one-event result.** Rotation helped in-sample, but that came from a single rotation, which is too small a sample to trust.
- **Winners were cut early.** All 4 OOS rotations closed positions that were already profitable, between about +1.4% and +5.3%. That cut off the right tail that the strategy's trailing stop is designed to capture.
- **The replacements were worse.** 3 of the 4 new entries hit the hard stop within 3 to 13 bars.
- **Extra costs and path changes.** Each rotation added round-trip trading costs and changed which trades the slots held afterward.

## Code quality was not the issue

The candidate compiled, and its 10 new rotation tests passed. It also passed the existing fill-safety regression suites (18/18 and 10/10), fault injection, isolated-margin, rate-limit, and websocket suites. The idea was rejected on performance and risk, not on implementation.

## Decision

**NO-DEPLOY.** Control Tower kept v17.2c in production and reported the result to the CEO at 06:20, about 10 minutes after the CEO's question. The CEO later confirmed the decision.

## Takeaways

- An intuitive improvement from human-style trading was tested rather than assumed. The data showed it would have nearly halved out-of-sample return and increased drawdown.
- Letting winners run mattered more than switching to the next attractive signal.
- A single favorable in-sample event was not treated as evidence. The out-of-sample result decided.
