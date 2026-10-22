# Live Trading

> Use a **demo account** first. The live module has only been tested against a fake MT5 in the test suite, not against a real broker.

## Requirements

- Windows (or a Windows VPS)
- The MT5 terminal installed, running and logged in
- `pip install -e ".[live]"`

The Python API talks to your local terminal. It does not connect to MT5 servers directly.

## Credentials

Set environment variables (never hardcode or commit credentials; `.env` is git-ignored):

```powershell
$env:MT5_LOGIN="12345678"
$env:MT5_PASSWORD="your-password"
$env:MT5_SERVER="YourBroker-Demo"
```

If `MT5_LOGIN` is unset, the account already logged into the terminal is used.

## Run

```bash
mt5-bot live
```

Stop with Ctrl+C.

## What each cycle does (every `POLL_SECONDS`)

1. Read account equity.
2. Trail stops on the bot's own open positions.
3. Work out which symbols the account size may trade ([[Risk Management]]).
4. For each symbol: fetch M1 and M15 candles, choose a mode, compute the signal.
5. If there's a signal and the risk limits allow it, size the trade and send the order.

## Output files

- `trading_bot.log`: decisions and results
- `trade_history.csv`: every order sent

Orders are tagged with `MAGIC_NUMBER` and a comment (`auto-bot-scalp` or `auto-bot-day`). The bot only manages positions carrying its own magic number.

## Before trusting it

- Confirm the symbol names match your broker (some use suffixes like `EURUSD.m`).
- Orders use IOC fill mode. Some brokers require FOK or RETURN; change it in `place_order` in `live.py` if orders are rejected.
- Check that the symbols' contract sizes and minimum lots fit your account size.
- Watch the first trades manually and compare them with the log.

See [[Troubleshooting]] if something fails.
