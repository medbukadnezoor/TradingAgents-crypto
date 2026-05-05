# ADR-0003: SQLite Journal for MVP

Status: accepted

Date: 2026-05-05

## Context

The MVP needs durable local state for decisions, risk outcomes, exchange responses, reconciliation, operator notes, and replay. It does not need a networked database.

SQLite keeps local setup small while still supporting transactional writes and WAL mode.

## Decision

Use SQLite as the MVP `TradeJournal`.

The journal stores:

- Agent runs.
- Trade intents.
- Risk decisions.
- Account snapshots.
- Orders.
- Reconciliation events.
- Operator notes.

WAL mode should be enabled by the journal implementation.

## Consequences

- The MVP remains easy to run locally.
- Postgres and multi-user storage are deferred.
- Replays can run from journal data without calling the LLM again.
- Idempotency checks can query local durable state before order submission.

## Verification

- Integration tests must prove valid and rejected fake exchange runs write expected journal rows.
- Duplicate `client_order_id` values must not create duplicate orders after restart.
- Replay tests must reprocess stored raw output through current parser and `RiskGate`.

