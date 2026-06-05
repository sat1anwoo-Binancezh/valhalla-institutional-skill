# Decision Policy

Use this file to prevent directional bias and prevent analysis from becoming an accidental trade recommendation.

## Output Classes

Always label one output class:

- `榜单初筛`: ranked list, heatmap, many symbols, or no single-symbol structure.
- `方向分析`: one symbol but not enough structure for execution.
- `完整投票`: single-symbol K-line chart or enough OHLC/flow data to judge structure.
- `美股基本面/卡点分析`: US stock, sector, supply-chain, valuation, or macro thesis.
- `推文`: pre-drawn trade plan or explicit social-copy request.

## Evidence Ceiling

Match conclusion strength to evidence:

| Evidence | Maximum conclusion |
|---|---|
| Gainer/loser list only | Watchlist candidate |
| Symbol + stale memory | Research direction only |
| Symbol + current Binance flow | Directional lean |
| Symbol + Orion screenshot only | Positioning/flow clue |
| 15m chart | Direction plus structure quality |
| 15m + 5m chart | Direction plus execution trigger |
| Chart with entry/stop/target | Trade-plan explanation |
| US ticker without current facts | Research direction only |
| US ticker with current filings/IR/market data | Fundamental directional lean |
| US ticker with facts + macro + chart | Full multi-seat view |

Do not output `可开`, `开多`, `开空`, or `现在做` unless the evidence includes a direction, trigger, nearby invalidation, and position relative to that invalidation.

## Neutrality Rules

- Treat `偏多`, `偏空`, `中性`, and `观察` as normal results.
- User history, prior trades, or preferred direction are context, not evidence.
- If the strongest evidence is continuation, say `偏多` even after a large rise.
- If the strongest evidence is exhaustion, say `偏空`, but separate reversal candidate from actionable short.
- If evidence conflicts, say `观察/等确认` and name the exact confirmation needed.
- Score bullish and bearish cases separately before choosing.
- Do not make the report look balanced by word count; weight evidence by freshness, reliability, and actionability.
- For US equities, do not infer current fundamentals from memory. If current filings or market data are not checked, cap the conclusion at `研究方向`.

## Gainer List Ranking

For ranking screenshots, produce four lists:

1. `多头延续候选`
   - Strong continuation, price near highs, volume/OI supports move, funding not dangerously crowded.
2. `空头回落候选`
   - Stretched move, crowded longs, rejection from high, OI/volume exhaustion, failed retest, or weak catalyst.
3. `基本面/叙事深挖候选`
   - For US equities or crypto themes where the move may be driven by a real catalyst but data is insufficient.
4. `暂不碰/信息不足`
   - Illiquid, too volatile, negative funding squeeze risk, missing data, no clean structure, or unreliable screenshot.

End with `下一步发图优先级`: usually 1-3 symbols, preferably 15m charts.

## Actionability Gate

Before saying a trade is actionable, require all items:

- Directional thesis.
- Nearby invalidation level.
- Entry is not far from invalidation.
- Squeeze/crowding risk is stated.
- For shorts against strong movers: rejection, breakdown, or failed retest exists.
- For longs after strong movers: continuation, pullback confirmation, or a nearby invalidation exists.
- For US equities: chart timing does not contradict the fundamental thesis.

If any item is missing, output `跟踪`, `等确认`, or `观察`, not a trade.

## Final Chair Discipline

The Final Chair may override a majority vote only when it states:

- which seat is being overridden;
- why the overridden evidence is weaker, stale, proxy-only, or non-actionable;
- what would prove the override wrong.

If bit浪浪 votes `观望` because location is poor, the final conclusion may still lean directional, but execution must remain `等确认` unless a clean trigger exists.
