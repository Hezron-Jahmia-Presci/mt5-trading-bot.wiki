# Strategies

The bot has two strategies and decides between them every cycle.

## Mode selection

1. If equity is at least `MIN_EQUITY_FOR_DAY_TRADING` **and** the day-trading conditions hold, use **day trading**.
2. Otherwise, if the scalping conditions hold, use **scalping**.
3. Otherwise, do nothing (**no trade**).

Day trading is preferred when its conditions are met because it targets bigger, cleaner moves.

## Scalping (M1 candles)

**Conditions (must all pass):**
- At least 20 candles of data.
- ATR(14) as a percentage of price is within the symbol's `atr_pct_min` to `atr_pct_max` band (not dead, not news-like chaos).
- Spread as a percentage of price is at most the symbol's `max_spread_pct`.

**Signal:**
- **Buy:** EMA(5) crosses above EMA(13) and RSI(7) is below 70.
- **Sell:** EMA(5) crosses below EMA(13) and RSI(7) is above 30.

RSI acts as a "not already stretched" filter. In practice a cross right after a sharp reversal often has RSI already past the limit, so some crosses are intentionally skipped.

## Day trading (M15 candles)

**Condition:** ADX(14) is at least the symbol's `adx_threshold` (a real trend exists).

**Signal:**
- **Buy:** last close is above EMA(21) **and** above the highest high of the previous 20 candles.
- **Sell:** last close is below EMA(21) **and** below the lowest low of the previous 20 candles.

## Stops and targets

Stop-loss and take-profit are a percentage of the entry price, set per symbol and per mode (see the profile table in [[Configuration]]). Trailing stops are described in [[Risk Management]].

## Honest framing

These are common, publicly documented techniques. Filters try to trade only when the strategy tends to work, but that is a heuristic, not a guarantee.
