# Locktower Methodology Proxy

Use this when a symbol is not directly covered by the cached Locktower OHLC universe, but the user provides a K-line screenshot or Binance Futures pair data.

Do not abstain just because the exact symbol is not cached. Locktower contains transferable technical-analysis methods from trader profiles and factor families. Cast a lower-confidence proxy vote.

## Proxy Vote Blocks

Treat the proxy as three internal Locktower blocks:

1. **Trend/momentum technicians**
   - Vote bullish when price breaks out, holds high, makes higher highs/higher lows, and momentum expands.
   - Vote bearish when breakout fails, price loses the impulse base, or momentum divergence appears.

2. **Mean-reversion/range-fade technicians**
   - Vote bearish when there is vertical extension, blow-off candle, upper wicks, exhaustion at resistance, or parabolic move far from base.
   - Vote bullish when a flush reaches prior base/support and sellers fail to continue.

3. **Risk/squeeze technicians**
   - Vote bullish-risk when funding is negative, shorts are crowded, or repeated failed breakdowns suggest squeeze risk.
   - Vote bearish-risk when funding is positive, longs crowded, OI/volume expands into exhaustion, or the chart shows distribution.

## Pattern Mapping

Use these mappings when reading screenshots:

- **Impulse + high consolidation + second push**: trend/momentum bullish, mean-reversion cautious, squeeze risk against shorts.
- **Single vertical candle + immediate upper/lower whipsaw**: trend bullish short-term, mean-reversion bearish, execution wait-for-trigger.
- **Breakout above long compression with volume/MACD expansion**: trend bullish unless price loses breakout base.
- **Parabolic extension after stale/weak narrative**: mean-reversion bearish candidate, but require breakdown confirmation.
- **MACD still expanding**: avoid early hard short unless price rejects a key level.
- **MACD histogram shrinking after high retest**: bearish setup quality improves.
- **Negative funding during rally**: short squeeze risk; downgrade immediate short.
- **Positive funding during rally**: long crowding; upgrade reversal risk.

## Output Format

Summarize as:

```text
锁妖塔方法论代理票：
- 趋势/动量派：
- 均值回归/反突破派：
- 风险/逼空派：
综合：偏多 / 偏空 / 低置信偏多 / 低置信偏空
置信度：高 / 中 / 低
```

Use `low` confidence when only a screenshot is available and no OHLC/funding/OI data is checked. Use `medium` when screenshot plus Binance Futures fields are visible. Use `high` only when direct script output or sufficient OHLC data is available.

## Principle

The market rarely invents completely new patterns. Transfer the method, but be honest about confidence. The proxy vote is a disciplined simulation of how Locktower-style technical traders would read the chart, not a claim that the original 99 profiles literally voted on that symbol.
