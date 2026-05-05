# Product Spec: CEX Demo Agent Lab

Working title: CEX Demo Agent Lab

Goal: adapt this TradingAgents-crypto fork so it can reliably run demo trading on one centralized exchange with strict engineering boundaries, tests, logs, and fail-closed execution.

MVP exchange: OKX Demo Trading, spot-only.

Later adapters: Bybit Demo and Binance Spot Demo/Testnet.

## Product framing

This project treats TradingAgents-crypto as an analysis harness, not an already-complete execution bot.

```text
TradingAgents-crypto
  -> Structured TradeIntent
  -> Deterministic RiskGate
  -> OKX Demo ExchangeAdapter
  -> TradeJournal and Reconciliation
```

Reliable demo trading means the system can:

1. Connect to a demo CEX account.
2. Fetch market and account state.
3. Ask TradingAgents for a decision.
4. Convert the decision into strict structured data.
5. Reject unsafe or malformed decisions.
6. Place a demo order only when allowed.
7. Fetch and reconcile order status.
8. Persist every decision and exchange response.
9. Avoid duplicate orders after restart.
10. Fail closed when anything is uncertain.

Reliable does not mean profitable, autonomous, multi-exchange, multi-asset, live-money capable, high-frequency, margin/perps ready, chart-vision enabled, or RWA-ready.

## Product principles

| Principle | Product rule |
| --- | --- |
| Keep things organised | Use explicit modules, strict schemas, domain glossary, ADRs, and a small issue backlog. |
| Stay in the loop, test, QA | Every demo order must be inspectable. The operator reviews logs and checks before config changes. |
| READ, you can't trust anything it says | LLM output is untrusted input. Exchange docs, code, logs, and tests outrank model claims. |
| Don't outsource your learning | Runbooks and decision logs must help the operator learn from failures. |
| DO NOT LET LOC GROW | MVP has a hard scope and soft LOC budget. No plugin architecture or dashboard in MVP. |
| Just because you can doesn't mean that you should | No leverage, perps, live funds, RWA instruments, or agent swarm expansion in MVP. |
| Co-design things | Operator, code, tests, exchange behavior, and agent prompts are designed together. Major decisions become ADRs. |

## MVP scope

Included:

- One CEX demo account.
- One exchange adapter: OKX Demo spot.
- One execution mode: demo only.
- One order style: small spot limit order.
- One or two symbols: `BTC-USDT` and `ETH-USDT`.
- One decision cadence: manual trigger or scheduled candle-close trigger.
- One agent path: TradingAgents to `TradeIntent`.
- One deterministic `RiskGate`.
- One persistent `TradeJournal`.
- One CLI entry point.
- One smoke test against demo exchange.
- One local operator runbook.

Excluded:

- Live trading.
- Multi-account grading.
- Multi-exchange routing.
- Bybit or Binance adapters.
- Perps, futures, options, leverage, and margin.
- RWA/tokenized stocks/XAUT.
- Multimodal chart vision.
- Full web dashboard.
- Backtesting engine.
- Capital allocation.
- Model tournament.
- LLM self-modifying prompts.
- Autonomous 24/7 deployment.

## Target user

The primary user is a technical operator-builder who wants to experiment with LLM-assisted trading decisions in a demo CEX environment without giving the LLM direct control over funds.

User jobs:

- Run one command and see whether the agent would trade.
- Guarantee every order is demo-only.
- Automatically reject unsafe decisions.
- Read exactly why a decision was accepted or rejected.
- Replay past runs without calling the LLM again.
- Use tests to prove the execution path works.
- Keep the codebase small enough to understand.

## Architecture

```text
Operator CLI
  -> MarketDataProvider
  -> TradingAgents Runner
  -> TradeIntent Parser
  -> RiskGate
  -> TradeJournal for rejection
  -> OKX Demo Adapter for approved orders
  -> Reconciliation
  -> TradeJournal final state
```

The exchange adapter is not exposed as a direct LLM tool in MVP. The model produces structured intent only; deterministic code decides what happens next.

## Technical stack

- Language: Python 3.11+
- Core repo: this TradingAgents-crypto fork
- Schemas: Pydantic
- Tests: pytest
- Type checking: pyright or mypy
- Lint/format: ruff
- Storage: SQLite WAL mode
- Exchange API: native OKX Demo adapter first
- Optional later normalization: CCXT
- CLI: Typer or argparse
- Config: pydantic-settings plus `.env`
- Logging: structlog or standard logging with JSON formatter
- Secrets: environment variables only

## Public application interface

The main implementation target is one public orchestration function:

```python
def run_demo_trade_once(
    *,
    symbol: str,
    decision_provider: TradingDecisionProvider,
    exchange: ExchangeAdapter,
    risk_gate: RiskGate,
    journal: TradeJournal,
    config: RuntimeConfig,
) -> RunResult:
    ...
```

Tests should exercise this interface before OKX or TradingAgents integration is introduced.

## TradeIntent schema

The MVP schema is intentionally narrow:

```json
{
  "run_id": "2026-05-05T10:30:00Z_BTC-USDT",
  "venue": "okx-demo",
  "symbol": "BTC-USDT",
  "decision": "ENTER",
  "side": "BUY",
  "order_type": "LIMIT",
  "price": 64200.0,
  "quantity_quote": 10.0,
  "confidence": 0.61,
  "rationale": "BTC is holding above short-term support; demo test only."
}
```

Not allowed in MVP:

- Market orders.
- Stop losses.
- Take profits.
- Leverage.
- Position sizing by account equity.
- Multi-leg orders.
- Conditional orders.
- Trailing stops.
- Perp funding logic.
- Portfolio optimization.

## RiskGate rules

The `RiskGate` must reject if:

- `TRADING_ENABLED` is false.
- Environment is not `demo`.
- Exchange adapter reports production/live mode.
- Symbol is not in allowlist.
- Decision is `HOLD`.
- Side is `NONE`.
- Order type is not `LIMIT`.
- Price is missing.
- Quantity quote is missing.
- Quantity quote exceeds `MAX_DEMO_ORDER_QUOTE`.
- Quantity quote is below exchange minimum notional.
- Price is too far from last price.
- Confidence is below configured minimum.
- Instrument spec is missing min quantity, tick size, or min notional.
- Account quote balance is insufficient.
- Client order ID was already used.

Default MVP settings are captured in `.env.example` and must fail closed.

## Execution behavior

MVP places small spot limit orders only.

Each order must have a deterministic `client_order_id`, derived from stable run inputs such as `run_id`, symbol, side, price, and quote quantity. Retrying the same run must not submit duplicate orders.

After `place_limit_order`, the system must record the raw exchange response, fetch order status, record normalized status, cancel stale unfilled orders after `CANCEL_AFTER_SECONDS`, and record cancellation response.

## Persistence model

Use SQLite for MVP. Postgres is a later milestone.

Tables:

- `agent_runs`
- `trade_intents`
- `risk_decisions`
- `orders`
- `account_snapshots`
- `reconciliation_events`
- `operator_notes`

Every `AgentRun` should be replayable without another LLM call.

## TradingAgents integration

Integration adds one narrow output contract at the end of the existing analysis flow:

```text
TradingAgents raw output
  -> DecisionNormalizer
  -> TradeIntent
```

The final prompt must say:

- You are not placing an order.
- You are proposing a `TradeIntent` for a demo-only system.
- Return only JSON matching the schema.
- If uncertain, return `HOLD`.
- Never claim an order was placed.
- Never choose symbols outside the provided allowlist.

Parser behavior:

- Accept only valid JSON.
- Validate with Pydantic.
- Reject unknown fields unless explicitly allowed.
- Normalize symbol names.
- Clip nothing silently.
- Record parse failures.
- Return `HOLD` on parse failure only if configured.
- Otherwise fail closed.

## CLI

Planned commands:

```bash
agentlab doctor
agentlab instruments
agentlab account
agentlab run-once --symbol BTC-USDT
agentlab run-once --symbol BTC-USDT --no-submit
agentlab reconcile --run-id <run_id>
agentlab cancel-open --symbol BTC-USDT
agentlab journal --last 20
agentlab replay --run-id <run_id>
```

## QA and testing strategy

Test layers:

- Unit tests: schema validation, symbol normalization, risk rules, quantity rounding, idempotency.
- Integration tests with `FakeExchangeAdapter`: orchestration, rejection, journal records, duplicate prevention, stale order cancellation.
- Contract tests for OKX Demo Adapter: account, instrument, last price, tiny limit order, fetch order, cancel order.
- Replay tests: old raw output still parses or fails explicitly.
- Smoke tests: doctor, account, run-once no-submit, run-once demo submit.

Tracer slices:

1. Fake exchange, no LLM.
2. RiskGate rejects unsafe intent.
3. OKX demo connectivity.
4. OKX demo tiny limit order.
5. TradingAgents integration.
6. Full run.

## Definition of done

MVP is done when:

1. `CONTEXT.md` exists with the domain glossary.
2. ADR-0001, ADR-0002, and ADR-0003 exist.
3. `agentlab doctor` passes.
4. `agentlab account` fetches OKX demo account state.
5. FakeExchange integration tests pass.
6. OKX demo contract tests pass when credentials are present.
7. TradingAgents output is parsed through a strict schema.
8. Invalid LLM output cannot place orders.
9. RiskGate rejects disallowed symbols and excessive order size.
10. A tiny demo limit order can be placed, fetched, and cancelled.
11. Re-running the same `run_id` cannot create duplicate orders.
12. Every run is persisted in the TradeJournal.
13. Replay works without another LLM call.
14. README contains setup and safety instructions.
15. Operator runbook contains daily QA checklist.
16. No live trading code path exists.

## Later milestones

After MVP only:

- Internal paper broker.
- Bybit and Binance adapters.
- Account grading.
- Full deterministic risk engine.
- Multimodal chart and order book analyst.
- XAUT and RWA instrument support.
- Perps/futures support.
- Read-only dashboard.
- Tiny live-readiness review.

## Source references from original spec

- TradingAgents-crypto fork: `https://github.com/0x0funky/TradingAgents-crypto`
- OKX API guide: `https://my.okx.com/docs-v5/en/`
- Bybit Demo Trading Service: `https://bybit-exchange.github.io/docs/v5/demo`
- Binance Spot Demo Mode: `https://developers.binance.com/docs/binance-spot-api-docs/demo-mode/general-info`
- CCXT manual: `https://github.com/ccxt/ccxt/wiki/Manual`
- Matt Pocock skills: `https://github.com/mattpocock/skills`
- Dictionary of AI coding: `https://github.com/mattpocock/dictionary-of-ai-coding`

