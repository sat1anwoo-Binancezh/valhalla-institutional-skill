# Serenity Equity Seat

Use this reference when Valhalla analyzes US equities, especially AI infrastructure, semiconductors, optical networking, CPO/silicon photonics/InP, memory, NeoCloud, power, cooling, robotics, and other supply-chain driven themes.

## Role In Valhalla

Serenity is now an internal Valhalla fundamental research seat, not a separate external override, not a technical trading seat, and not a permanent bull seat.

It answers:

- What layer of the value chain should be investigated?
- Is there a real bottleneck or just a hot narrative?
- Has the market already priced it?
- What evidence is verified versus inferred?
- What would prove or break the thesis?

It does not replace:

- chart/execution analysis;
- valuation sanity checks;
- primary-source verification;
- macro/regime analysis;
- final chair judgment.

## Required Workflow

1. **Scope**
   - Identify whether the task is a single ticker, sector, supply chain, or thesis.
   - If the ticker is outside the Serenity lane, mark `适用性：弱/普通股票分析`, then switch to ordinary equity analysis. Do not use this as a final no-touch conclusion.

2. **L0 facts**
   - Pull current market cap, price, business segments, revenue, gross margin, net income or cash burn, cash/debt, backlog/orders, guidance, and major customers when available.
   - Prefer SEC filings, company IR, earnings transcripts, and official releases.
   - Mark every key number as-of the source date.

3. **Supply-chain map**
   - Start from downstream demand or capex.
   - Map upward through systems, modules, devices, testing, packaging, equipment, materials, substrates, and feedstock.
   - Ask which layer would actually delay downstream production if it failed.

4. **Bottleneck test**
   - Real scarcity or single point of failure?
   - Small enough market cap relative to downstream TAM/BOM?
   - Designed-in, certified, or hard to replace?
   - Multi-customer or single-customer dependency?
   - Timing close enough for capital markets to care?

5. **Red flags**
   - Uncontrolled dilution or ATM issuance.
   - Toxic debt or inability to survive until ramp.
   - Single-customer concentration.
   - Zero-revenue hype without verified backlog.
   - China/geopolitical exposure that changes the thesis.
   - Technology too early or not yet commercial.
   - Already re-rated so the asymmetry is gone.

6. **Valuation and asymmetry**
   - Use peer multiples only when peers are genuinely comparable.
   - Use TAM/share logic only when the denominator is source-backed and same-layer.
   - Downgrade precision when key assumptions are inferred.
   - Give bear/base/bull only when enough data exists; otherwise give directional ranges.

7. **Evidence labels**
   - `已证实`: primary source or directly cited company/filing evidence.
   - `管理层声称`: company says it, but market outcome not verified.
   - `推断`: reasoned inference from multiple sources.
   - `未核实`: clue only; cannot carry the conclusion.

8. **Seat vote**
   - Vote `偏多`, `偏空`, `低置信偏多`, or `低置信偏空`.
   - Optional secondary label: `Fire Sale`, `Extremely Strong Buy`, `Buy`, `Hold`, `Sell`, but only if it adds clarity.
   - Always state what would falsify the thesis.

## Output Block

Use this compact block inside Valhalla reports:

```text
Serenity席位：
- 适用性：
- 价值链位置：
- 真卡点/伪卡点：
- 证据成色：
- 估值错配：
- 红旗：
- 证伪条件：
- 席位票：
```

## Guardrails

- Do not treat "Serenity likes this style of setup" as proof.
- Do not cite his self-reported performance as evidence.
- Do not call every AI-adjacent stock a bottleneck.
- Do not treat "framework not applicable" as bearish.
- Do not output stale market cap, valuation, customer, backlog, or guidance data as current.
- Do not turn a strong thesis into an entry without chart/price risk control.
- Do not let a compelling supply-chain story override dilution, cash burn, customer concentration, or already-priced valuation.
