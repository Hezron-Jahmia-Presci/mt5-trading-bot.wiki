# Troubleshooting

## Backtest

**"No trades generated"**
The condition filters never passed. Check the symbol's volatility band in [[Configuration]], and use enough data (the strategy needs about 450+ M1 bars before the M15 lookback is ready).

**Only scalping trades appear**
Each symbol's equity slice is below `MIN_EQUITY_FOR_DAY_TRADING`. Raise `--equity` or reduce the symbol count.

**Run is slow**
Indicators are recomputed on every bar. Expect roughly 10 ms per M1 bar per symbol. Test fewer symbols or less data while iterating.

**"Missing data file for EURUSD: expected data/EURUSD.csv"**
With `--data-dir`, files must be named `<SYMBOL>.csv`.

**"CSV missing required columns"**
The file needs `time, open, high, low, close`.

**`skipped_oversize` is high**
The account slice is too small for that symbol's minimum lot. This is the safety guard working. See [[Risk Management]].

## Live

**"Could not import the MetaTrader5 package"**
Live trading needs Windows and `pip install -e ".[live]"`. The package does not install on macOS or Linux.

**"MT5 initialize() failed"**
Make sure the MT5 terminal is installed, running and logged in, and that `MT5_LOGIN`, `MT5_PASSWORD` and `MT5_SERVER` are correct.

**"DEMO_MODE_ONLY is True but this is not a demo account"**
Working as intended. Log into a demo account. Only change `DEMO_MODE_ONLY` once you fully understand the risk.

**Orders rejected (for example invalid fill mode, retcode 10030)**
Your broker doesn't support IOC filling. Change `type_filling` in `place_order` in `live.py` to `ORDER_FILLING_FOK` or `ORDER_FILLING_RETURN`.

**Nothing happens / "sitting out" in the log**
Normal: the filters are not met (low volatility, wide spread, no trend). Check `trading_bot.log` for the reason.

**Symbol not found**
Your broker may use a different name or suffix. Adjust the names in `Config.SYMBOLS`, the tiers and the profiles.

**Trailing stop skipped**
The new stop would sit closer than the broker's minimum stop distance. This is logged and is harmless.
