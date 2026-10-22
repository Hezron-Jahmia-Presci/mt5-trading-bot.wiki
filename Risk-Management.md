# Risk Management

Risk rules are deterministic code, deliberately not AI-driven. All values are in `config.py` ([[Configuration]]).

## Position sizing

Each trade risks `RISK_PER_TRADE_PCT` of equity (default **0.5%**):

```
lots = (equity x risk%) / (stop distance in price x account-currency value per 1.0 price move per lot)
```

The result is snapped to the broker's volume step and clamped to its min/max lot.

**Currency handling.** For symbols not quoted in the account currency (for example USDJPY, whose P&L is in yen), the value per price unit must be converted. Live trading uses MT5's `trade_tick_value / trade_tick_size`, which handles this. The backtester converts using `backtest/specs.py`.

## Minimum-lot guard

On small accounts the broker's minimum lot can risk far more than intended. If the forced size would exceed `MAX_RISK_OVERSHOOT_MULT` (default **2x**) the intended risk, the bot **skips the trade** instead of taking it oversized.

## Account-wide limits

| Rule | Default | Effect |
| --- | --- | --- |
| `MAX_DAILY_LOSS_PCT` | 2.0 | Halts new trades for the rest of the day once equity is down this much from the day's start |
| `MAX_OPEN_POSITIONS` | 2 | No new trade while this many are open |
| `MAX_DAILY_TRADES` | 10 | No new trade after this many opened in a day |
| `MIN_EQUITY_FOR_DAY_TRADING` | 1000 | Below this, only scalping is allowed |

The daily counters reset at the start of each new day.

## Symbol tiers

Small accounts are kept off volatile instruments:

| Equity | Allowed symbols |
| --- | --- |
| under 100 | EURUSD, GBPUSD |
| 100 to under 2,000 | + USDJPY, BTCUSD |
| 2,000 to under 3,000 | + XAUUSD |
| 3,000 and above | + XAGUSD |

## Trailing stops

The stop is only ever tightened, never loosened:

1. **Activation:** nothing happens until the trade is 40% of the way to take-profit (`TRAIL_ACTIVATION_FRACTION_OF_TP`).
2. **Lock-in:** once active, the stop is at least breakeven plus a buffer of 15% of the original stop distance (`TRAIL_BREAKEVEN_BUFFER_FRACTION_OF_SL`).
3. **Trail:** it then follows price at 50% of the original stop distance (`TRAIL_DISTANCE_FRACTION_OF_SL`).

## Demo-only safety switch

While `DEMO_MODE_ONLY = True`, the live bot refuses to start on a non-demo account.
