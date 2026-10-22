# Quick Start

## Run a backtest

```bash
mt5-bot backtest
```

With no options this uses **synthetic (fake) data**, takes about 40 seconds, and prints a per-symbol summary. It also writes:

- `results/backtest_trades.csv`: every simulated trade
- `results/equity_curves.png`: equity curve per symbol

> Synthetic data only proves the **mechanics** work (position sizing, stop-loss/take-profit fills, trailing stops, daily-loss halts). It is a random walk, so its profit numbers say nothing about real markets.

## Common options

```bash
mt5-bot backtest --symbols EURUSD XAUUSD      # test specific symbols
mt5-bot backtest --equity 12000               # larger account (enables day trading, see below)
mt5-bot backtest --bars 6000 --seed 7         # longer / different synthetic run
mt5-bot backtest --data-dir data              # use real CSV data
mt5-bot backtest --no-plot                    # skip the PNG
mt5-bot backtest --help
```

## Why only scalping runs by default

Default equity is $5,000 split evenly across 6 symbols, about $833 each. Day trading is locked below `MIN_EQUITY_FOR_DAY_TRADING` ($1,000), so only scalping is exercised. Use `--equity 12000` to see day-trading trades too.

## Reading the results

See [[Backtesting]] for what each column means. To use real prices, see the real-data section there.
