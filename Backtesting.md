# Backtesting

`mt5-bot backtest` replays candles bar by bar through the same strategy and risk code the live bot uses, simulating fills, SL/TP exits, trailing stops, spread cost and every risk rule.

## Using real data

Put one M1 CSV per symbol in a folder, named `<SYMBOL>.csv`:

```
time,open,high,low,close,tick_volume
2025-01-06 00:00:00,1.03512,1.03520,1.03508,1.03515,87
```

Required: `time, open, high, low, close`. `tick_volume` is optional. `time` must be parseable as a datetime.

```bash
mt5-bot backtest --data-dir data --equity 10000
```

Ways to get M1 data: export from MT5's history center or Strategy Tester, pull with `copy_rates_range()` on a machine with the terminal, or use a data vendor. Use several weeks or more across different market regimes. A few days says almost nothing. CSVs in `data/` are git-ignored.

## Reading the output

| Column | Meaning |
| --- | --- |
| `trades` | Round-trip trades taken |
| `net_pnl`, `return_pct` | Profit/loss in dollars and as % of that symbol's starting equity |
| `skipped_oversize` | Signals skipped by the minimum-lot guard |
| `win_rate_pct` | % of trades closed in profit |
| `max_drawdown_pct` | Worst peak-to-trough dip of the equity curve |
| `profit_factor` | Gross profit / gross loss (above 1.0 means winners outweigh losers) |
| `avg_win`, `avg_loss` | Average dollar size of winners and losers |

`results/backtest_trades.csv` lists every trade (symbol, direction, mode, lots, entry/exit time and price, exit reason, P&L, running equity) so you can audit individual trades.

## Simulator assumptions

- **Entry:** signal on a closed M1 bar, filled at the **next** bar's open plus half the spread (no look-ahead).
- **Exits:** each bar's high/low is checked against SL and TP. If one bar touches both, it is scored as a stop-loss (conservative). Stops fill at the stop price with no gap slippage.
- **Day-trading candles:** M15 bars are resampled from M1 and only **completed** bars are shown to the strategy.
- **P&L currency:** converted to USD (USDJPY uses `contract_size / price`). Match contract sizes in `backtest/specs.py` to your broker.
- **Not modelled:** slippage beyond spread, swaps, commissions, partial fills, news events.
- **Equity split:** total equity is divided evenly across tested symbols, each simulated independently.

## Synthetic data

The default data is a seeded, volatility-clustered random walk. It is reproducible (same seed gives the same result on any machine) and exists only to verify mechanics. Its performance numbers are meaningless as an estimate of real results.

## Tips for trustworthy results

- Test on data the settings were **not** tuned on.
- Be suspicious of great results on short samples.
- Compare before and after any parameter change using the same data.
- Remember the limits in [[Known Limitations]].
