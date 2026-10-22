# Known Limitations

Please read these before trusting any result.

## Validation

- **Not validated on real data.** The strategy parameters are illustrative starting points. Synthetic backtests prove mechanics only.
- **Live module untested against a real broker.** It is tested against a fake MT5.

## Backtest simulation

- Each symbol is simulated independently on an equal slice of equity, so `MAX_OPEN_POSITIONS` and `MAX_DAILY_TRADES` apply **per symbol** in backtests but **account-wide** live.
- `SYMBOL_TIERS` gating is not applied in backtests.
- With the default $5,000 across 6 symbols, only scalping is exercised.
- Fills use the next bar's open plus a fixed spread. No slippage, gaps, swaps or commissions.
- A bar that touches both SL and TP is scored as a loss.
- The backtester assumes a USD account.
- Weekend and session structure are not modelled in the synthetic data.

## Live vs backtest differences

- Live evaluates the still-forming candle; the backtest evaluates closed candles.
- Spreads in the backtest are fixed approximations.

## Strategy

- Both strategies are standard techniques with no guaranteed edge.
- Scalping with a percent-of-price stop is sensitive to spread and execution quality, which backtests approximate poorly.
- Parameter tuning on a single data sample risks overfitting.

## Not financial advice

Nothing in this project or wiki is investment advice.
