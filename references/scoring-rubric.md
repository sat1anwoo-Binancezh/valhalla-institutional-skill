# Direction-Neutral Scoring Rubric

Score bullish and bearish cases separately. Do not start from the user's preferred direction. Use half-points when useful and explain the reason.

## Bullish Continuation Score

0: no continuation evidence.  
3: trend is up, but entry is late or confirmation is incomplete.  
5: price breaks or holds a key level, volume/OI support the move, and pullbacks are controlled.

Signals:
- higher highs/higher lows on the relevant timeframe;
- breakout retest holds;
- volume expands on advances and contracts on pullbacks;
- funding is not dangerously long-crowded;
- mark/index premium is not extreme;
- 5m trigger is close to invalidation when execution is requested.

## Bearish Reversal/Continuation Score

0: no bearish evidence.  
3: move is stretched or support is weakening, but trigger is incomplete.  
5: rejection, failed retest, support loss, or downside continuation appears with volume/flow confirmation.

Signals:
- high-level rejection, upper wicks, or failed breakout;
- support/base is lost and retest cannot reclaim it;
- OI/volume expands into breakdown or exhaustion;
- funding and positioning show crowded longs;
- MACD/volume momentum contracts after a high retest;
- 5m short trigger is close to invalidation when execution is requested.

## Observe/No-Trade Risk Score

0: clean structure and clear invalidation.  
3: mixed evidence, mid-range price, or incomplete trigger.  
5: noisy range, far from invalidation, squeeze risk, poor liquidity, or contradictory seats.

Signals:
- price is in the middle of a range;
- both long and short invalidations are far away;
- funding/OI imply squeeze risk against the intended direction;
- liquidity is thin or wicks are disorderly;
- Binance flow, Locktower proxy, and bit浪浪 disagree sharply;
- only a gainer list is available.

## Flow/Crowding Score

Score separately for long and short pressure:

- Bullish flow: taker buy dominance, rising OI with rising price, controlled funding, mark/index not overextended.
- Bearish flow: taker sell dominance, rising OI with falling price, crowded positive funding during failed highs, or falling OI during a rally.
- Squeeze risk: negative funding during rally warns against shorting; positive funding during breakdown warns against longing.
- Source quality: Binance official flow is preferred for Binance Futures; Orion is valid only when a real screenshot/page was provided or browsed; proxy flow must be labeled low confidence.

## Macro/Regime Score

Use mainly for US equities, indices, BTC/ETH, and rate/liquidity-sensitive trades:

- Bullish regime: index/sector breadth supports the asset, rates/dollar are not pressuring valuation, risk appetite is improving.
- Bearish regime: rates/dollar/volatility pressure the asset, sector leadership is fading, or an imminent macro event makes timing poor.
- Neutral regime: macro is mixed, not material to the trade horizon, or current data was not checked.

## Execution Quality Score

0: no valid entry; only a broad idea.  
3: direction is plausible but needs confirmation.  
5: trigger, invalidation, and target path are clear and close enough to manage risk.

Signals:
- visible key level;
- entry is close to invalidation;
- stop logic is structural, not arbitrary;
- enough liquidity for the pair;
- move has room before the next major support/resistance;
- 15m structure and 5m trigger agree.

## Summary Labels

Return these labels:

- `偏多跟踪`: bullish score leads, but execution may still need confirmation.
- `偏空跟踪`: bearish score leads, but execution may still need confirmation.
- `观察/等确认`: no-trade risk is high or evidence conflicts.
- `暂不碰`: data is insufficient, liquidity is poor, or invalidation is not controllable.

Actionable wording such as `可开多` or `可开空` requires:

- a directional score clearly leads;
- no-trade risk is not high;
- execution quality is at least 4;
- invalidation is explicit and nearby.
