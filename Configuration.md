# Configuration

All settings live in `src/mt5_bot/config.py` in the `Config` class. After changing anything, re-run the backtest ([[Backtesting]]) and the tests ([[Development]]).

All SL/TP and volatility values are **percent of price**, so one rule set works across forex, metals and crypto. The numbers are illustrative starting points. Tune them on real data.

## General settings

| Setting | Default | Meaning |
| --- | --- | --- |
| `DEMO_MODE_ONLY` | `True` | Live bot refuses non-demo accounts |
| `SYMBOLS` | 6 symbols | Universe the bot may consider |
| `SYMBOL_TIERS` | see [[Risk Management]] | Which symbols by account size |
| `SCALP_TIMEFRAME` / `DAY_TIMEFRAME` | `M1` / `M15` | Candle timeframes |
| `CANDLE_LOOKBACK` | 100 | Candles given to the strategy (live and backtest) |
| `RISK_PER_TRADE_PCT` | 0.5 | Equity risked per trade |
| `MAX_DAILY_LOSS_PCT` | 2.0 | Daily loss halt |
| `MAX_OPEN_POSITIONS` | 2 | Concurrent positions |
| `MAX_DAILY_TRADES` | 10 | Trades per day |
| `MAX_RISK_OVERSHOOT_MULT` | 2.0 | Skip trade if min lot risks more than this x intended |
| `MIN_EQUITY_FOR_DAY_TRADING` | 1000 | Day-trading unlock |
| `TRAILING_ENABLED_SCALP` / `_DAY_TRADING` | `True` | Toggle trailing per mode |
| `TRAIL_ACTIVATION_FRACTION_OF_TP` | 0.4 | When trailing starts |
| `TRAIL_DISTANCE_FRACTION_OF_SL` | 0.5 | Trail distance |
| `TRAIL_BREAKEVEN_BUFFER_FRACTION_OF_SL` | 0.15 | Minimum lock-in |
| `ADX_PERIOD` | 14 | ADX length |
| `MAGIC_NUMBER` | 20260910 | Tags the bot's own orders |
| `POLL_SECONDS` | 15 | Live loop interval |
| `LOG_FILE` / `TRADE_LOG_FILE` | `trading_bot.log` / `trade_history.csv` | Live output files |

## Per-symbol profiles (percent of price)

| Symbol | ADX min | ATR% min / max | Max spread % | Scalp SL / TP | Day SL / TP |
| --- | --- | --- | --- | --- | --- |
| EURUSD | 22 | 0.02 / 0.15 | 0.02 | 0.05 / 0.08 | 0.15 / 0.30 |
| GBPUSD | 22 | 0.02 / 0.18 | 0.02 | 0.06 / 0.09 | 0.18 / 0.35 |
| USDJPY | 22 | 0.02 / 0.15 | 0.02 | 0.05 / 0.08 | 0.15 / 0.30 |
| BTCUSD | 18 | 0.15 / 4.0 | 0.15 | 0.30 / 0.45 | 1.00 / 2.00 |
| XAUUSD | 20 | 0.05 / 1.00 | 0.05 | 0.10 / 0.15 | 0.30 / 0.60 |
| XAGUSD | 20 | 0.08 / 1.50 | 0.08 | 0.15 / 0.22 | 0.40 / 0.80 |

Symbols not listed fall back to `DEFAULT_PROFILE`.

## Adding a symbol

1. Add it to `SYMBOLS` and to the relevant `SYMBOL_TIERS` list.
2. Add an entry to `SYMBOL_PROFILES`.
3. For backtesting, add its contract size (and quote-currency flag if not USD-quoted) to `INSTRUMENT_SPECS` in `backtest/specs.py`.

## Credentials

Live credentials are **environment variables**, never config: `MT5_LOGIN`, `MT5_PASSWORD`, `MT5_SERVER`. See [[Live Trading]].
