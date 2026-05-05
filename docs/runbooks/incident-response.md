# Incident Response Runbook

## First response

If anything unexpected happens:

1. Set `TRADING_ENABLED=false`.
2. Stop any running process.
3. Do not rerun the same command until the journal and exchange state are inspected.
4. Preserve logs and the SQLite journal.
5. Record an operator note for the affected `run_id`.

## Demo order concern

If a demo order may be open unintentionally:

1. Run the planned `agentlab journal --last 20`.
2. Identify `exchange_order_id` and symbol.
3. Run the planned `agentlab reconcile --run-id <run_id>`.
4. If still open, run the planned `agentlab cancel-open --symbol <symbol>`.
5. Reconcile again and record the final state.

## Duplicate order concern

1. Search the journal for the `run_id`.
2. Search for matching `client_order_id`.
3. Confirm whether the exchange accepted one order or more.
4. If duplicate prevention failed, keep `TRADING_ENABLED=false` until a regression test exists and passes.

## LLM output concern

1. Inspect raw model output.
2. Inspect parsed `TradeIntent`.
3. Confirm unknown fields, malformed JSON, and unsafe values fail closed.
4. Add a replay fixture before changing parser behavior.

## Escalation rule

Do not proceed to live trading from an incident. Live trading requires a separate live-readiness milestone, ADR, adapter, tests, manual approval gate, and security review.

