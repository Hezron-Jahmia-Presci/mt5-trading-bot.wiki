# Installation

Requires **Python 3.10 or newer**.

```bash
git clone <your-repo-url>
cd mt5-trading-bot
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
```

Then choose what you need:

| Command | Installs | Use for |
| --- | --- | --- |
| `pip install -e .` | pandas, numpy, matplotlib | Backtesting (any OS) |
| `pip install -e ".[dev]"` | + pytest, ruff | Development and tests |
| `pip install -e ".[live]"` | + MetaTrader5 | Live/demo trading (**Windows only**) |

Verify the install:

```bash
mt5-bot --help
```

Next: [[Quick Start]].
