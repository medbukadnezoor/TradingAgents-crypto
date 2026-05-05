# ADR-0001: OKX Demo Spot as First Venue

Status: accepted

Date: 2026-05-05

## Context

The MVP needs one centralized exchange demo venue that can prove account reads, instrument reads, tiny spot limit orders, order fetch, cancellation, reconciliation, and fail-closed behavior.

OKX Demo Trading supports API demo trading and requires the `x-simulated-trading: 1` header for demo requests. That requirement is useful because the adapter can make demo mode explicit and testable.

Bybit and Binance demo/testnet support are useful later, but adding them now would increase abstraction pressure before one venue is boringly reliable.

## Decision

Use a native OKX Demo spot adapter as the first MVP venue.

The MVP supports:

- Venue: `okx-demo`.
- Market type: spot only.
- Symbols: `BTC-USDT` and `ETH-USDT` initially.
- Order type: small limit orders only.

The adapter must always send `x-simulated-trading: 1`. No production OKX adapter exists in MVP.

## Consequences

- Exchange-specific code is acceptable in the first adapter.
- CCXT is deferred until after the OKX path passes the same contract tests.
- Bybit and Binance become later adapters, not part of MVP.
- Any live trading work requires a separate ADR and new adapter.

## Verification

- Contract tests must prove account, instrument, price, place, fetch, and cancel behavior against demo when credentials are present.
- Static or unit tests must assert that no live adapter is importable in MVP.

