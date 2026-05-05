# Decisions

Updated: 2026-05-05 14:00 +0700

## Durable decisions
- `AGENTS.md` remains the canonical contract for cross-tool instructions.
- `CLAUDE.md` and `GEMINI.md` are generated compatibility shims and should be synced from `AGENTS.md`.
- Session continuity must live in repo-local files instead of chat memory alone.
- ADR-0001: OKX Demo spot is the first venue.
- ADR-0002: LLM produces `TradeIntent` only.
- ADR-0003: SQLite is the MVP `TradeJournal`.
- Live trading, leverage, perps, Bybit, Binance, dashboards, and autonomous deployment are excluded from MVP.

## Imported legacy context
- No legacy completion log was imported.

## Review notes
- Revisit package layout before Issue 2 implementation because the original product spec proposes `src/agentlab`, while this inherited repo currently uses top-level packages and ignores `src/`.
