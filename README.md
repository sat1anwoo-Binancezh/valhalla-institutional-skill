# Valhalla Institutional Skill

Valhalla Institutional is a trigger-based multi-asset trading research skill for Codex. It analyzes Binance Futures crypto pairs and US equities through structured seats, then produces an evidence-weighted final chair conclusion.

It is designed for disciplined analysis, not automatic trading and not continuous monitoring.

## What It Does

- Analyzes Binance Futures symbols, screenshots, K-line charts, and gainer lists.
- Analyzes US equities, AI supply-chain names, semiconductor/power/cooling/robotics themes, and macro-sensitive stocks.
- Runs seat-based voting instead of one-shot directional guessing.
- Separates direction, setup quality, and execution permission.
- Treats long, short, neutral, and observe as equally valid outcomes.
- Requires invalidation and actionability before using trade-entry language.

## Standard Workflow

Valhalla follows a fixed process so that future analysis stays objective:

1. Classify the asset.
   - Binance Futures crypto routes to the Crypto Desk.
   - US equities route to the US Equity Desk.
   - Ambiguous symbols require one clear assumption or one short clarification.

2. Classify the input.
   - Gainer list: candidate screening only.
   - Single symbol without chart: directional analysis only.
   - 15m chart: structure and direction.
   - 15m + 5m chart: structure plus execution trigger.
   - Pre-drawn entry/stop/target box: short trade-plan tweet unless full voting is requested.

3. Run seats in order.
   - Crypto: bit浪浪 -> Binance -> Orion if real evidence exists -> Locktower -> Final Chair.
   - US equities: Serenity -> facts/valuation -> macro/regime -> chart/execution -> Final Chair.

4. Score both sides.
   - Bullish case, bearish case, and observe/no-trade case are scored separately.
   - Strong evidence wins; word count does not.

5. Apply the Actionability Gate.
   - A trade is actionable only when direction, trigger, invalidation, and crowding risk are all clear.
   - Otherwise the output must remain tracking, waiting, or observe.

6. Produce the report.
   - Lead with the conclusion.
   - Show seat votes.
   - Show strongest evidence and strongest counter-evidence.
   - State invalidation and next data needed.

## Core Seats

### Crypto Desk

Default order:

1. `bit浪浪 execution seat`
   - Reads 15m structure first and 5m trigger second.
   - Must speak before final voting.
   - Can vote strong long, long, observe, short, or strong short.

2. `Binance official flow seat`
   - Uses Binance Futures official public data as the preferred source.
   - Covers funding, OI, taker pressure, basis, liquidity, and positioning.

3. `Orion positioning seat`
   - Uses Orion only when a real Orion screenshot/page/data is provided or explicitly browsed.
   - Never labels Binance API output as Orion.

4. `Locktower technical consensus`
   - Uses direct Locktower output when available.
   - Uses methodology proxy when a symbol is unsupported instead of abstaining mechanically.

5. `Final Chair`
   - Combines evidence, explains disagreement, and caps conclusions when execution is weak.

### US Equity Desk

Default order:

1. `Serenity bottleneck seat`
   - Internal Valhalla fundamental seat.
   - Tests whether a real supply-chain bottleneck exists or the market is only chasing narrative.

2. `Facts and valuation seat`
   - Requires current facts for market cap, filings, earnings, guidance, backlog, debt, dilution, and valuation.

3. `Macro/regime seat`
   - Checks rates, dollar, liquidity, market breadth, sector regime, and event risk.

4. `Chart/execution seat`
   - Separates thesis from timing and invalidation.

5. `Final Chair`
   - Produces the final institutional view.

## Output Modes

- `quick`: for pre-drawn trade plans, simple screenshots, and quick ranking.
- `standard`: default one-symbol or one-chart voting.
- `deep`: for US equities, macro, disputed conclusions, or complex research.

## Important Guardrails

- A gainer list is only a candidate screen, not an entry signal.
- A directional lean is not an executable trade.
- `可开多`, `可开空`, `入场`, or `现在做` requires the Actionability Gate.
- Orion evidence must be real and current; otherwise the Orion seat says `未调用/无真实数据`.
- News/OpenNews is optional and not a default voting seat.
- US equity facts must be current; stale or unchecked facts cap the conclusion.
- Macro is a weighting factor, not a vague override.

## Repository Layout

```text
.
├── SKILL.md
├── agents/
│   └── openai.yaml
├── references/
│   ├── bit-langlang-seat.md
│   ├── decision-policy.md
│   ├── evidence-and-artifacts.md
│   ├── locktower-consensus.md
│   ├── locktower-methodology-proxy.md
│   ├── macro-regime-seat.md
│   ├── market-structure-chamber.md
│   ├── news-chamber.md
│   ├── orion-positioning-seat.md
│   ├── report-template.md
│   ├── scoring-rubric.md
│   ├── serenity-equity-seat.md
│   └── source-playbook.md
└── evals/
    └── regression-cases.md
```

## Installation

Clone or copy this folder into your Codex skills directory:

```powershell
Copy-Item -Recurse . "$env:USERPROFILE\.codex\skills\crypto-trader-refined"
```

Then start a new Codex session or reload skills.

## How To Maintain This Skill

Edit the source copy in this repository first, then copy it into the local Codex skills directory:

```powershell
$src = "."
$dst = "$env:USERPROFILE\.codex\skills\crypto-trader-refined"
Copy-Item -Recurse -Force "$src\SKILL.md" "$dst\SKILL.md"
Copy-Item -Recurse -Force "$src\agents" "$dst\agents"
Copy-Item -Recurse -Force "$src\references" "$dst\references"
Copy-Item -Recurse -Force "$src\evals" "$dst\evals"
```

After changes, validate with Codex's skill creator validator:

```powershell
$env:PYTHONUTF8 = "1"
python "$env:USERPROFILE\.codex\skills\.system\skill-creator\scripts\quick_validate.py" "$dst"
```

Before changing behavior, update `evals/regression-cases.md` when the change protects a rule that should not regress.

## Example Prompts

```text
用英灵殿分析 DOGEUSDT 15分钟K线，正规投票。
```

```text
这张图我已经画好盈亏比，帮我写一条开单推文。
```

```text
用英灵殿分析 NVDA，美股机构级，Serenity、宏观、估值和技术都要投票。
```

```text
这是 Binance Futures 涨幅榜，先做榜单初筛，告诉我下一步优先发哪几个15分钟图。
```

## Regression Discipline

The `evals/regression-cases.md` file captures behavior that must not regress:

- gainer lists do not become trade calls;
- bit浪浪 speaks before final voting;
- unsupported Locktower symbols use proxy methodology;
- Orion is never invented;
- Binance remains the preferred futures source;
- Serenity is not a permanent bull seat;
- macro does not override facts without causal linkage.

## Disclaimer

This skill is a research and decision-support workflow. It does not execute trades, guarantee returns, or provide personalized financial advice. Use position sizing, risk controls, and independent judgment.
