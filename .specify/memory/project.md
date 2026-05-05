# Project Memory

Updated: 2026-05-05 14:00 +0700
Primary sources: `AGENTS.md`, `.ai/context/PROJECT_STATE.md`

## What this project is
TradingAgents-crypto is being prepared as CEX Demo Agent Lab: a demo-only reliability harness where the inherited TradingAgents analysis flow proposes a strict `TradeIntent`, deterministic code evaluates it through `RiskGate`, and only approved intents can become OKX demo spot limit orders.

## Stable facts
- MVP venue is OKX Demo spot.
- The base repo is treated as analysis code, not a complete execution bot.
- `TradeIntent` is not an order.
- LLM output is untrusted input.
- MVP must fail closed and must not contain a live trading path.
- Workflow Manager v2 is initialized in this repo.

## Current status snapshot
- Foundation docs, ADRs, runbooks, and backlog are being established.
- No `agentlab` execution code has been implemented yet.

## Open questions
- Exact package layout for MVP implementation is still open: use `src/agentlab` as specified, or adapt to the existing top-level package layout after inspecting packaging constraints.

## Next validation step
Run `workflow sync`, `workflow doctor --write-report`, and the currently available pytest suite after changing workflow artifacts.
