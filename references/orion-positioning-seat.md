# Orion Positioning Seat

Use this only when the user provides Orion Terminal screenshots/data or explicitly asks to browse `https://screener.orionterminal.com/`.

## Role

Orion is a positioning and screener aggregation seat. It can improve read-through on:

- unusual open interest or holder/position changes;
- crowded long or short conditions;
- abnormal volume, funding, or liquidation clusters if visible;
- ranking lists and cross-symbol selection.

It does not replace Binance official data for Binance Futures symbols. It is a secondary source unless Binance is unavailable.

## Source Rules

- `Binance official API` is the preferred source for Binance Futures when accessible.
- `Orion screenshot` is valid only for the visible data in the user's image.
- `Orion browsed page` is valid only if actually opened and inspected during the current run.
- If Orion was not inspected or provided, mark `Orion席位：未调用/无真实数据`.
- Never call local Binance output, memory, or inference `Orion`.

## Voting

Vote:

- `偏多`: positioning supports continuation and no obvious crowding danger.
- `偏空`: positioning shows crowded longs, weakening participation, failed continuation, or reversal risk.
- `低置信偏多`: weak/partial positioning evidence leans supportive, but confirmation is incomplete.
- `低置信偏空`: weak/partial positioning evidence leans crowded, stale, or reversal-prone, but confirmation is incomplete.
- `unavailable`: no real Orion evidence.

## Output Block

```text
Orion持仓异动席：
- 数据状态：未调用 / 用户截图 / 已浏览Orion
- 关键读数：
- 拥挤/逼空风险：
- 席位票：
- 置信度：
```

## Interpretation

Treat Orion as a flow/crowding seat. It can strengthen or weaken an entry, but it cannot alone create an actionable trade without chart structure and invalidation.
