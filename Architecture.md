# Architecture

```
src/mt5_bot/
├── config.py          # all tunable settings
├── indicators.py      # EMA, RSI, ATR, ADX
├── strategy.py        # filters, signals, trailing stop, mode selection, symbol tiers
├── risk.py            # position sizing + daily/open/trade-count limits
├── live.py            # MetaTrader5 connection and execution loop
├── cli.py             # `mt5-bot backtest` / `mt5-bot live`
└── backtest/
    ├── engine.py      # candle-by-candle simulator
    ├── data.py        # synthetic data, CSV loader, M15 resampling
    ├── specs.py       # contract sizes and quote-currency handling
    ├── metrics.py     # summary statistics
    └── plotting.py    # equity-curve chart
```

## Design principles

- **Single source of truth for strategy.** `strategy.py` and `risk.py` are pure Python over pandas data and plain numbers, with no MT5 dependency. The live bot and the backtester both call them.
- **MT5 isolated in one file.** Only `live.py` imports `MetaTrader5`. The CLI imports it lazily, so everything else works on any OS.
- **Deterministic risk.** Sizing and limits are plain rules, easy to test.
- **Config in one place.** Tests and experiments can override `Config` attributes directly.

## Data flow (one decision)

```
candles --> select_mode_and_check --> day_trading_signal / scalping_signal
                                              |
                                  RiskManager.can_open_new_trade
                                              |
                                  RiskManager.calculate_position_size
                                              |
                          live.place_order   OR   engine opens simulated Position
```

## Backtest engine loop

For each M1 bar: check open positions for SL/TP, update trailing stops, record equity, then (if allowed) evaluate mode, signal and risk, and queue an entry at the **next** bar's open.
