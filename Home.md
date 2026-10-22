# MT5 Trading Bot Wiki

An adaptive [MetaTrader 5](https://www.metatrader5.com/) trading bot with a built-in backtester. It picks between a scalping strategy and a breakout day-trading strategy based on market conditions, sizes every trade by fixed percentage risk, and sits out when conditions are poor.

> **Warning:** Educational and experimental software, not financial advice. It has **not** been validated on real market data. Backtest on real data, then paper-trade on a **demo account**, before risking money. Leveraged trading can lose more than you deposit.

## Start here

| I want to... | Go to |
| --- | --- |
| Install it | [[Installation]] |
| Run my first backtest | [[Quick Start]] |
| Understand what the bot does | [[Strategies]] and [[Risk Management]] |
| Change settings | [[Configuration]] |
| Backtest on real data | [[Backtesting]] |
| Run on a demo account | [[Live Trading]] |
| Understand the code layout | [[Architecture]] |
| Contribute or run the tests | [[Development]] |
| Fix a problem | [[Troubleshooting]] |
| Know what it can't do | [[Known Limitations]] |

## Key ideas

- **One strategy codebase.** The backtester and the live bot call the same functions, so what you backtest is what you trade.
- **Runs anywhere for backtests.** Only live trading needs Windows and the MT5 terminal.
- **Safety first.** The live bot refuses to run on a real account while `DEMO_MODE_ONLY = True`.