# Demo Setup Runbook

## Safety posture

This repo is demo-only for the MVP.

Defaults must fail closed:

- `ENVIRONMENT=demo`
- `TRADING_ENABLED=false`
- `ALLOW_LIVE_TRADING=false`
- `ALLOW_LEVERAGE=false`
- `ALLOW_MARKET_ORDERS=false`

Do not add live credentials to this repo. Do not paste API keys into the web UI.

## Local setup

1. Create a virtual environment.

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

2. Install existing repo dependencies.

   ```bash
   pip install -r requirements.txt
   ```

3. Copy the environment template.

   ```bash
   cp .env.example .env
   ```

4. Add OKX demo credentials to `.env`.

   Required keys:

   - `OKX_DEMO_API_KEY`
   - `OKX_DEMO_API_SECRET`
   - `OKX_DEMO_API_PASSPHRASE`

5. Keep `TRADING_ENABLED=false` until `agentlab doctor`, fake exchange tests, and account connectivity all pass.

## Planned checks after CLI implementation

```bash
agentlab doctor
agentlab instruments
agentlab account
agentlab run-once --symbol BTC-USDT --no-submit
```

Only after explicit operator review:

```bash
TRADING_ENABLED=true agentlab run-once --symbol BTC-USDT
```

## Workflow manager checks

Run this after workflow docs or `AGENTS.md` changes:

```bash
workflow sync
workflow doctor --write-report
workflow status
```

