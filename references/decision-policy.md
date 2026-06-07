# Decision Policy

Use this file to force a long/short decision while preventing weak evidence from becoming an accidental immediate-entry recommendation.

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
| Gainer/loser list only | Long/short candidate ranking |
| Symbol + stale memory | Low-confidence long/short plan |
| Symbol + current Binance flow | Directional long/short plan |
| Symbol + Orion screenshot only | Positioning-biased long/short plan |
| 15m chart | Long/short plan plus structure quality |
| 15m + 5m chart | Long/short plan plus execution trigger |
| Chart with entry/stop/target | Trade-plan explanation |
| US ticker without current facts | Low-confidence long/short plan |
| US ticker with current filings/IR/market data | Fundamental long/short plan |
| US ticker with facts + macro + chart | Full multi-seat view |

Always choose `开多计划` or `开空计划`. Do not output `可开`, `开多`, `开空`, or `现在做` as immediate execution unless the evidence includes a direction, trigger, nearby invalidation, and position relative to that invalidation.

## Neutrality Rules

- Treat `开多计划` and `开空计划` as the only final directions.
- User history, prior trades, or preferred direction are context, not evidence.
- If the strongest evidence is continuation, say `偏多` even after a large rise.
- If the strongest evidence is exhaustion, say `偏空`, but separate reversal candidate from actionable short.
- If evidence conflicts, choose the side with better asymmetry and output `开多等触发` or `开空等触发`.
- Score bullish and bearish cases separately before choosing.
- Do not make the report look balanced by word count; weight evidence by freshness, reliability, and actionability.
- For US equities, do not infer current fundamentals from memory. If current filings or market data are not checked, cap execution at `等触发`.

## Gainer List Ranking

For ranking screenshots, produce four lists:

Before ranking, perform a compact row-by-row scan for each visible symbol:

- `Background/narrative`: what the token is, whether the move has a real catalyst, durable narrative, or only ticker-level heat.
- `Binance futures flow`: 24h quote volume, funding, basis, open interest, global long/short ratio, top-trader position ratio, and taker buy/sell ratio when accessible.
- `15m structure`: range position, 1h/4h momentum, volume expansion/cooling, and whether price is near high, already rejected, or mid-range.
- `Execution caveat`: whether the symbol needs a continuation trigger or a failed-retset/rejection trigger before action.

Do not promote a symbol solely because it is top-ranked by percentage change. The screen should explain why each priority candidate can keep rising or why it is likely near exhaustion.

1. `优先开多候选`
   - Strong continuation, price near highs, volume/OI supports move, funding not dangerously crowded.
2. `优先开空候选`
   - Stretched move, crowded longs, rejection from high, OI/volume exhaustion, failed retest, or weak catalyst.
3. `低置信开多候选`
   - Bullish asymmetry exists but data, trigger, or liquidity is incomplete.
4. `低置信开空候选`
   - Bearish asymmetry exists but data, trigger, or liquidity is incomplete.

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

If any item is missing, output `开多等触发` or `开空等触发`, not immediate-entry language.

## Final Chair Discipline

The Final Chair must choose long or short. It may override a majority vote only when it states:

- which seat is being overridden;
- why the overridden evidence is weaker, stale, proxy-only, or non-actionable;
- what would prove the override wrong.

If bit浪浪 says the location is poor, the final conclusion still chooses long or short, but execution remains `等触发` unless a clean trigger exists.
