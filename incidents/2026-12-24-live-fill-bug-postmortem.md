# Postmortem: Live Fill-Detection Bug in the Hyperliquid Perp Bot

**Date:** 2026-12-24 (all times KST) · **System:** Hyperliquid live perp bot (isolated margin), on the CEO's always-on MacBook
**Severity:** High. Two live shorts were open with no stop-loss and were not tracked by the bot.
**Outcome:** Exposed positions closed at 03:41 and 03:42, net +$1.54 after fees. Hotfix live by ~03:43. Hardened v17.2c "fillsafe" deployed at 04:24, about 53 minutes after the first bad fill.

## Summary
At 03:31 the bot made its first live entries on this version: ENA short at 03:31:19 and WLD short at 03:31:25. Both filled on the exchange, but the bot read its own order result as *unfilled*. It skipped attaching the exchange stop-loss and skipped recording the positions in local state. Believing it held nothing, it kept entering the same shorts again.

## Impact
- The two shorts had no exchange stop-loss. The bot's second-level stop/exit logic and its kill-switch close only act on positions in local state, so neither covered them. Isolated margin was the only remaining protection.
- The bot stacked more shorts on the same coins because it did not know it already held them.
- From 03:31:26, reconciliation saw exchange positions missing from local state and halted new entries, but it could not adopt or protect the positions.
- The positions moved in our favor. The closes realized +$1.8305, or +$1.5417 after $0.2888 in fees.

## Timeline
| Time (KST) | Event |
|---|---|
| 03:31:19 / 03:31:25 | ENA and WLD short entries fill on the exchange. |
| 03:31:26 | Reconciliation flags a mismatch (bot: 0 positions, exchange: 2) and halts new entries. |
| ~03:40 | **Coin Team Lead** agent, checking the first live entry after a leverage change, finds both shorts unrecorded and unprotected. It reports to **Control Tower** without touching orders, state, or processes. |
| 03:41:35 | First reduce-only close by Control Tower. |
| 03:41:45–50 | The still-unpatched bot re-enters and stacks ENA and WLD again. |
| 03:42:36–37 | Second reduce-only close. All exposed positions are flat. |
| 03:42:35–47 | Hotfix written, pre-fix version backed up, bot restarted on the hotfix. |
| after restart | First post-fix entry (WLD short) is recorded with an exchange stop-loss. Reconciliation is synced again. |
| 04:13 | Coin Team Lead confirms the root cause with offline regression tests and reports three remaining gaps. |
| 04:22 | Coin Team Lead delivers the v17.2c "fillsafe" candidate with test results. |
| 04:24 | Control Tower deploys v17.2c. Existing positions carry over, reconciliation is synced, no duplicate stop-losses. |

## Root cause
The order-placement routine returned the filled quantity, but it did **not** include the boolean "filled" key that the entry logic checked. On a real fill that key was empty, so the check treated the order as unfilled and skipped both the stop-loss attachment and the state record. An offline mock reproduced this exactly.
A second weakness was in the same path: a rejected stop-loss order was not treated as a failure, so the emergency close never ran.

## Fix
**Hotfix (~03:42, Control Tower):** judge a fill by filled quantity > 0 instead of the missing flag, and treat a failed stop-loss response as an error so the emergency reduce-only close runs.

**v17.2c "fillsafe" (built by Coin Team Lead, deployed by Control Tower at 04:24)** closed the gaps the hotfix left:
- **Lost response:** after a lost exchange reply or entry error, the bot queries exchange positions and fill history to see whether the order filled. If it filled, the bot records the real quantity and attaches a stop-loss. If the check itself fails, new entries are blocked and the check is retried next cycle.
- **Emergency close:** the bot re-checks that the position is zero and retries if not. If it still cannot close, it keeps the position in state marked unprotected, so risk management and the kill switch can see it.
- **Reconciliation:** a position that exists only on the exchange is now adopted into state and given a stop-loss. Before, reconciliation only blocked new entries.

## Verification (offline mock exchange, network blocked)
| Check | Pre-fix | Hotfix | v17.2c |
|---|---|---|---|
| Real fill recorded and stop-loss attached | FAIL (bug reproduced) | PASS | PASS |
| Unfilled order stays unfilled | PASS | PASS | PASS |
| Rejected stop-loss triggers emergency close | FAIL | PASS | PASS |
| Partial-fill quantity consistent / no stacking | FAIL | PASS | PASS |
| Lost response after a real fill | FAIL | FAIL | PASS |
| Emergency close unfilled or response lost | FAIL | FAIL | PASS |
| Unexpected exchange position adopted and protected | blocked only | blocked only | PASS |

v17.2c passed the original regression suite 10/10 and an extended suite 18/18. Existing fault-injection, isolated-margin, rate-limit, and websocket suites passed with no new regressions. In live trading, the next entry after the hotfix was recorded with its stop-loss, and positions stayed in sync after the v17.2c deploy.

## Lessons and prevention
1. **Never trust a single response field.** Confirm fills from data the exchange must return, and cross-check exchange state when a response is missing or ambiguous.
2. **Verify every order outcome.** A stop-loss or close is not done until the exchange confirms it.
3. **Reconciliation should repair, not just block.** An unknown position must be adopted and protected.
4. **Turn incidents into tests.** The regression suite from this incident became the gate for later changes.
5. **Close exposure before fixing code.**

## Open items at the time
- Fill matching by client order ID was verified only in the mock and was to be confirmed on the next live entry.
- A position left unprotected after a failed emergency close was guarded by entry blocking, software stops, and the kill switch. Automatic re-attachment of the exchange stop-loss was left for later.
