# MVP Backlog

Build order:

1. Domain docs and ADRs.
2. Schemas.
3. FakeExchangeAdapter.
4. RiskGate.
5. SQLite TradeJournal.
6. `run_demo_trade_once`.
7. CLI.
8. OKX Demo Adapter.
9. TradingAgents decision provider.
10. Full demo smoke test.

## Issue 1: Create Project Domain Docs

Goal: establish shared language.

Tasks:

- Create `CONTEXT.md`.
- Define AgentRun, TradeIntent, RiskGate, ExchangeAdapter, and TradeJournal.
- Create ADR folder.
- Write ADR-0001, ADR-0002, and ADR-0003.
- Create project `AGENTS.md` pointing at global standards.

Acceptance:

- New contributor can explain `TradeIntent` vs `DemoOrder`.
- Tests and module names use glossary terms.

Status: foundation created. Keep docs updated as implementation begins.

## Issue 2: Build Domain Schemas

Goal: strict Pydantic models.

Tasks:

- Implement `InstrumentSpec`.
- Implement `AccountSnapshot`.
- Implement `TradeIntent`.
- Implement `RiskDecision`.
- Implement `ExecutionReport`.
- Implement `RunResult`.

Acceptance:

- Invalid decision values fail validation.
- Unknown or malformed symbols are not silently accepted.
- Invalid confidence values fail validation.

## Issue 3: Build FakeExchangeAdapter

Goal: test without network.

Tasks:

- Implement fake instrument specs.
- Implement fake account state.
- Implement fake place/fetch/cancel order.
- Support deterministic order status.

Acceptance:

- Integration tests can exercise full execution lifecycle without OKX.

## Issue 4: Build RiskGate MVP

Goal: deterministic rejection or approval.

Tasks:

- Implement allowlist check.
- Implement demo-only check.
- Implement max quote size.
- Implement min notional check.
- Implement price deviation check.
- Implement confidence check.
- Implement idempotency check.

Acceptance:

- Unsafe `TradeIntent` never reaches the exchange adapter.
- Every rejection has a human-readable reason.

## Issue 5: Build SQLite TradeJournal

Goal: persist every step.

Tasks:

- Create schema.
- Record agent run.
- Record trade intent.
- Record risk decision.
- Record execution report.
- Record reconciliation event.
- Add journal query command.

Acceptance:

- Full run can be replayed from journal.
- Raw LLM output and raw exchange response are stored.

## Issue 6: Build Application Service

Goal: one public orchestration function.

Tasks:

- Implement `run_demo_trade_once`.
- Inject dependencies.
- Record state at every step.
- Fail closed on exceptions.
- Return `RunResult`.

Acceptance:

- Integration test proves valid fake intent creates one fake order.
- Integration test proves invalid fake intent creates zero orders.

## Issue 7: Build OKX Demo Adapter

Goal: demo exchange connectivity.

Tasks:

- Implement authentication.
- Inject `x-simulated-trading: 1`.
- Fetch account.
- Fetch instrument.
- Fetch ticker/last price.
- Place limit order.
- Fetch order.
- Cancel order.
- Normalize response.

Acceptance:

- `agentlab doctor` passes with demo credentials.
- Contract test places and cancels a tiny demo order when explicitly enabled.
- No live endpoint mode exists in MVP.

## Issue 8: TradingAgents Decision Provider

Goal: convert TradingAgents output into `TradeIntent`.

Tasks:

- Wrap TradingAgents-crypto run.
- Add final JSON prompt.
- Store raw output.
- Parse strict `TradeIntent`.
- Reject malformed output.

Acceptance:

- Prose-only model output cannot place an order.
- Valid JSON output can pass to RiskGate.

## Issue 9: CLI

Goal: operator can use system.

Tasks:

- `agentlab doctor`
- `agentlab account`
- `agentlab run-once`
- `agentlab reconcile`
- `agentlab cancel-open`
- `agentlab journal`
- `agentlab replay`

Acceptance:

- Operator can run the MVP from terminal.
- Commands produce readable output.
- No command hides failures.

## Issue 10: QA Runbooks and Smoke Tests

Goal: make operation repeatable.

Tasks:

- Write demo setup runbook.
- Write daily QA runbook.
- Write incident response runbook.
- Add smoke test script.
- Add CI test command.

Acceptance:

- A new operator can set up demo mode from docs.
- Daily QA checklist is executable.

