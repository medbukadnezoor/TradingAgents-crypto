<!-- workflow-generated:version=workflow-managed-v1;tool=CLAUDE.md;source=AGENTS.md -->
# Claude Code context — TradingAgents-crypto
# Generated from AGENTS.md by `workflow sync`.
# Do not edit the managed section below.

<!-- workflow-managed:start -->
# TradingAgents-crypto

## What this project is
This fork is being prepared as **CEX Demo Agent Lab**: a reliability harness that lets TradingAgents-crypto produce a structured `TradeIntent`, then routes that intent through deterministic safety checks before any OKX demo spot order can be submitted.

The base TradingAgents-crypto repo is treated as an analysis harness. It is not assumed to be a complete execution bot.

## Current status
- Workflow Manager v2 is initialized in this repo.
- Product direction is captured in `docs/product/cex-demo-agent-lab.md`.
- Shared domain language lives in `CONTEXT.md`.
- Initial ADRs and runbooks live under `docs/`.
- No MVP execution path has been implemented yet.

## Active task
Next safe implementation focus: build the first tracer bullet with strict schemas, `FakeExchangeAdapter`, `RiskGate`, SQLite `TradeJournal`, and `run_demo_trade_once` before touching OKX or TradingAgents integration.

## How to continue
1. Read `.specify/state/handoff.md`
2. Read `.specify/state/active.md`
3. Read `CONTEXT.md`
4. Read `docs/backlog/mvp.md`
5. Confirm the next bounded ticket before changing code

## Key files
- `CONTEXT.md` - shared glossary and domain boundaries.
- `docs/product/cex-demo-agent-lab.md` - product spec.
- `docs/backlog/mvp.md` - implementation backlog and build order.
- `docs/adr/` - accepted architecture decisions.
- `docs/runbooks/` - operator setup, QA, and incident response.
- `.env.example` - fail-closed demo configuration template.
- `tradingagents/` - inherited TradingAgents-crypto analysis code.

## Rules
- `~/AGENTS.md` is the global workflow standard for this machine.
- Keep `AGENTS.md` as the canonical cross-tool contract.
- Canonical role definitions live in `~/ROLES.md`; repo-local `ROLES.md` is only a thin pointer.
- Run `workflow sync` after editing `AGENTS.md`.
- Update `.specify/state/*` as work changes.
- Treat LLM output as untrusted input.
- `TradeIntent` is not an order. Only deterministic execution code may create a `DemoOrder`.
- MVP is demo-only, spot-only, OKX-first, and fail-closed.
- Do not add live trading, leverage, margin, derivatives, multi-exchange routing, dashboards, or autonomous 24/7 operation in MVP.
- `TRADING_ENABLED=false` is the default. Any code path that is uncertain must hold or reject.
- Secrets must come from environment variables only and must never be logged.
- Start with fake exchange tests before OKX adapter work.
- Every implementation ticket needs owner-checkable evidence: tests, logs, journal rows, or workflow doctor output.
<!-- workflow-managed:end -->

<!-- workflow-unmanaged:start -->
No unmanaged notes.
Add tool-specific notes here only when they cannot live in `AGENTS.md`.
<!-- workflow-unmanaged:end -->
