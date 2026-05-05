# ADR-0002: LLM Produces TradeIntent Only

Status: accepted

Date: 2026-05-05

## Context

TradingAgents-crypto is a multi-agent analysis framework. The MVP needs to add reliable execution boundaries without giving an LLM direct exchange authority.

LLM output is untrusted input. A model can hallucinate order status, produce malformed JSON, choose disallowed symbols, or overstate confidence.

## Decision

The LLM may only produce a structured `TradeIntent`.

It cannot:

- Call `place_order`.
- Access exchange keys.
- Change config.
- Edit symbol allowlists.
- Bypass `RiskGate`.
- Claim an order was placed.

The execution system may create a `DemoOrder` only after deterministic parsing, validation, risk evaluation, idempotency checks, and demo-only adapter checks.

## Consequences

- The final TradingAgents integration is a narrow adapter and parser.
- Parser failures fail closed.
- Replays can evaluate old model output without another LLM call.
- Deterministic tests, not model summaries, prove safety.

## Verification

- Prose-only model output cannot place an order.
- Invalid JSON cannot place an order.
- Unknown fields are rejected unless explicitly allowed.
- `TradeIntent` values are persisted before risk evaluation.

