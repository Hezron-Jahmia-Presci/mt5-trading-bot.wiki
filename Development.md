# Development

## Setup

```bash
pip install -e ".[dev]"
```

## Tests and lint

```bash
pytest -q          # about 40 seconds
ruff check .
```

CI (GitHub Actions) runs lint, the tests on Python 3.10, 3.11 and 3.12, and a backtest smoke run on every push and pull request.

## What the tests cover

- Indicators: sane ranges and behavior.
- Strategy: trailing-stop rules (never loosens), symbol tiers, mode selection, signal behavior.
- Risk: sizing, the minimum-lot guard, daily loss halt, trade and position caps.
- Backtest engine: accounting reconciles (final equity equals start plus total P&L), no look-ahead in the M15 window, stop-loss exits, reproducible data, CSV loading.
- Regression tests for two real bugs: USDJPY currency conversion and M15 look-ahead.
- Live module: runs against a **fake MetaTrader5**, so it is tested on any OS.

## Changing strategy or risk logic

1. Edit `strategy.py`, `risk.py` or `config.py`.
2. Add or update a test.
3. Run `pytest -q` and `ruff check .`.
4. Re-run the backtest and compare against the previous results on the same data.

## Conventions

- Keep MT5-specific code in `live.py`.
- Keep strategy and risk functions pure so both live and backtest can share them.
- Never commit credentials, logs, results or market data (all are in `.gitignore`).
