# Evidence And Artifacts

Use this when a report is deep, disputed, repeated, or when the user asks for a rigorous audit trail.

## Evidence Labels

Label major evidence:

- `primary`: official exchange API, SEC filing, company IR, earnings transcript, official announcement.
- `secondary`: reputable market data, established financial media, analyst transcript summaries.
- `aggregator`: Orion, screeners, dashboards, ranking lists, social/news aggregators.
- `user-screenshot`: visible user-provided image only.
- `proxy`: Locktower methodology proxy, inferred chart read, missing direct data.
- `memory`: prior local research or skill knowledge; never enough for current facts.

## Run Metadata

For full/deep reports, include a compact metadata block when useful:

```text
证据状态：
- 运行模式：quick / standard / deep
- 数据来源：Binance / Orion / 用户截图 / SEC/IR / 代理方法论 / 未取得
- 数据新鲜度：
- 无法验证项：
- 结论上限：
```

## Seat Record

Each voting seat should be reconstructable:

```text
席位记录：
- 席位：
- 数据来源：
- 方向票：
- 置信度：low / medium / high
- 最强证据：
- 最强反证：
- 行动限制：
```

## Failure Mode Registry

For complex or contested calls, name likely failure modes:

- `逼空/踩空`: positioning crowded against the trade.
- `假突破/假跌破`: price returns into range.
- `数据错配`: Binance, Orion, screenshot, or chart timeframe disagree.
- `宏观事件`: CPI/FOMC/earnings invalidates intraday read.
- `估值已反映`: good story but no asymmetry left.
- `流动性不足`: small asset/name moves too violently to execute cleanly.

## Local Artifact Policy

Do not write files by default during ordinary analysis. If the user asks for persistent logs or the analysis is a research project, write artifacts under:

`C:\Users\Lenovo\shared\materials\valhalla_artifacts`

Recommended file names:

- `YYYYMMDD_symbol_vote.md`
- `YYYYMMDD_symbol_evidence.json`

Artifacts should store evidence and decisions, not private API tokens or account details.
