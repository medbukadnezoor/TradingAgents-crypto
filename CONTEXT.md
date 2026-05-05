# CEX Demo Agent Lab Context

## Purpose

CEX Demo Agent Lab adapts this TradingAgents-crypto fork into a small, testable demo-trading reliability harness.

The MVP is not a profitable trading system. It proves a safe pipe:

```text
TradingAgents-crypto analysis
  -> TradeIntent
  -> RiskGate
  -> OKX Demo spot adapter
  -> TradeJournal and reconciliation
```

## Core distinction

`TradeIntent` is not an order.

The agent may propose an intent. The deterministic application layer decides whether a `DemoOrder` can be created.

## Glossary

| Term | Meaning |
| --- | --- |
| AgentRun | One complete TradingAgents decision run for one symbol and one account context. |
| TradeIntent | Structured proposal emitted by the agent. It is not an order. |
| RiskDecision | Deterministic decision by the RiskGate: approve, reject, resize, or hold. |
| DemoOrder | Order submitted to the CEX demo environment after RiskGate approval. |
| ExecutionReport | Exchange response plus normalized order status. |
| TradeJournal | Persistent record of AgentRun, TradeIntent, RiskDecision, DemoOrder, fills, errors, and reconciliation results. |
| ExchangeAdapter | Interface that hides exchange-specific API details. |
| InstrumentSpec | Normalized rules for a symbol: min size, tick size, quote/base, fees, and market type. |
| RiskGate | Non-LLM safety module. It is the final authority before execution. |
| Reconciliation | Process of checking exchange state after an order request so local state matches exchange state. |
| Runbook | Human-readable instructions for setup, operation, failure handling, and QA. |
| KillSwitch | Configuration or command that prevents new orders. MVP uses `TRADING_ENABLED=false`. |

## MVP boundaries

Included:

- One CEX demo account.
- One exchange adapter: OKX Demo spot.
- One order style: small spot limit order.
- One or two symbols: `BTC-USDT` and `ETH-USDT`.
- One decision cadence: manual trigger or scheduled candle-close trigger.
- One deterministic `RiskGate`.
- One SQLite `TradeJournal`.
- One CLI entry point.

Excluded:

- Live trading.
- Multi-account grading.
- Multi-exchange routing.
- Bybit or Binance adapters.
- Perps, futures, options, leverage, and margin.
- RWA/tokenized stock/XAUT support.
- Multimodal chart vision.
- Full web dashboard.
- Backtesting engine.
- LLM self-modifying prompts.
- Autonomous 24/7 deployment.

## Safety rules

- Environment must be `demo`.
- Live trading is not supported in MVP.
- The OKX demo adapter must always inject `x-simulated-trading: 1`.
- LLMs cannot access exchange keys or call `place_order`.
- Unknown, malformed, or unsafe output must fail closed.
- Every accepted or rejected decision must be recorded.
- Duplicate `client_order_id` values must not create duplicate orders after restart.

## Build order

1. Domain docs and ADRs.
2. Schemas.
3. FakeExchangeAdapter.
4. RiskGate.
5. SQLite TradeJournal.
6. `run_demo_trade_once`.
7. CLI.
8. OKX Demo Adapter.
9. TradingAgents provider.
10. Full demo smoke test.

