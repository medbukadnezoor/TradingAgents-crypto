# Tech Context

Updated: 2026-05-05 14:00 +0700

## Stack
- Python 3.11+ target for new MVP code.
- Existing repo uses Python requirements files and a top-level `tradingagents/` package.
- Planned schemas: Pydantic.
- Planned tests: pytest.
- Planned lint/format: ruff.
- Planned type checking: pyright or mypy.
- Planned storage: SQLite WAL mode.
- Planned config: environment variables and `.env`.
- Planned exchange adapter: native OKX Demo spot first.
- zsh shell bridge in `scripts/workflow.sh` remains part of the Workflow Manager v2 memory contract, even if this repo does not currently add a local script at that path.

## Core commands
- `workflow init [--dry-run]`
- `workflow sync`
- `workflow status`
- `workflow doctor`
- `workflow open`
- `workflow list`
- `workflow close`
- `workflow save`
- Existing smoke check: `pytest`.
- Planned operator CLI: `agentlab doctor`, `agentlab account`, `agentlab run-once`, `agentlab replay`.

## Continuity workflow
1. Read `.specify/state/handoff.md`
2. Read `.specify/state/active.md`
3. Confirm the next safe step before changing code

## Important files
- `CONTEXT.md`
- `docs/product/cex-demo-agent-lab.md`
- `docs/backlog/mvp.md`
- `docs/adr/`
- `docs/runbooks/`
- `.env.example`
