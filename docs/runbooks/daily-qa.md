# Daily QA Runbook

Use this checklist before enabling demo order submission.

## Daily checklist

1. Run `agentlab doctor`.
2. Review the last 20 journal entries.
3. Check parse failures.
4. Check `RiskGate` rejection reasons.
5. Check orders that are not reconciled.
6. Check duplicate prevention behavior.
7. Check LLM rationale quality.
8. Check if config changed.
9. Write one operator note if anything surprising happened.

## Weekly review

1. Replay 10 random runs.
2. Compare raw model output to parsed `TradeIntent`.
3. Inspect rejected trades.
4. Inspect submitted demo trades.
5. Confirm no code paths were added without tests.
6. Review LOC growth.
7. Review ADRs for stale decisions.
8. Delete unused modules.

## Human review rule

Never accept the agent summary as proof.

Read:

- The code diff.
- The tests.
- The journal.
- The raw exchange response.
- The parsed `TradeIntent`.
- The `RiskGate` decision.

