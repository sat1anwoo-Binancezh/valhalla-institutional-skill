# Valhalla Institutional Skill / 英灵殿机构级分析 Skill

## 中文版

### 项目定位

英灵殿机构级分析 Skill 是一个触发式、多资产、席位制的交易研究工作流。它面向 Codex 使用，主要分析：

- Binance Futures 加密货币合约；
- 美股个股、AI 供应链、半导体、电力、散热、机器人、光模块等主题；
- 用户发送的 K 线截图、涨跌幅榜、交易计划截图；
- 多空方向、执行位置、失效条件、宏观环境和风险边界。

它不是自动交易机器人，不做持续监控，不保证收益，也不会默认看多或默认看空。它的核心目标是：用一套固定流程，把情绪化判断压低，把证据、席位投票、反证和执行条件摆到台面上。

### 核心原则

1. 最终方向只有开多计划和开空计划；证据不足时输出等触发，不输出观望/不碰作为最终结论。
2. 榜单只做初筛，不直接给开单建议。
3. 方向判断不等于可以入场。
4. 可执行交易必须同时具备方向、触发、附近失效位和拥挤风险说明。
5. 用户历史偏好不能成为方向证据。
6. Orion 数据必须是真实截图、真实页面或用户明确提供的数据，不能凭空假装调用。
7. 美股分析必须检查当前事实；没有当前事实，只能给研究方向。
8. 宏观只能作为权重，不能用一句“大环境不好/很好”粗暴覆盖个股证据。

### 标准分析流程

英灵殿每次被调用时按以下顺序工作：

1. **识别资产**
   - `BTCUSDT`、`DOGEUSDT`、`OPUSDT` 等合约走加密席位。
   - `NVDA`、`TSLA`、`CRDO`、`PLTR` 等美股走美股席位。
   - 如果符号有歧义，先做一个明确假设，必要时只问一个澄清问题。

2. **识别输入类型**
   - 涨幅榜/跌幅榜：只做候选池筛选。
   - 单个交易对但没有图：只做方向分析。
   - 15 分钟 K 线：判断结构和方向。
   - 15 分钟 + 5 分钟 K 线：判断结构并评估执行触发。
   - 已经画好入场、止损、止盈的图：默认直接写简短推文，不跑全体投票。

3. **按席位投票**
   - 加密：bit浪浪 -> Binance 官方流 -> Orion 真实持仓异动 -> 锁妖塔 -> Final Chair。
   - 美股：Serenity 卡点 -> 事实/估值 -> 宏观/市场状态 -> 技术执行 -> Final Chair。

4. **分别评估开多和开空理由**
   - 不能只写一个方向的理由。
   - 不能用篇幅制造“看起来平衡”。
   - 必须按证据强度、数据新鲜度和可执行性定权重。

5. **通过 Actionability Gate**
   - 没有清晰失效位，不说可开。
   - 远离触发位，不说可追。
   - 对强势标的做空，必须有冲高回落、破位或反抽失败。
   - 对强势标的做多，必须有延续结构、回踩确认或附近失效位。

6. **输出结论**
   - 先给一句话结论。
   - 再给席位投票。
   - 再给最强证据、最强反证、失效条件和下一步需要的数据。

### 加密席位

默认顺序：

1. `bit浪浪执行席`
   - 先看 15 分钟结构，再看 5 分钟触发。
   - 必须在最终投票前先独立发言。
   - 可以投：强多、偏多、偏多等触发、偏空等触发、偏空、强空。

2. `Binance官方资金流席`
   - Binance Futures 官方公共数据是合约分析的首选来源。
   - 关注资金费率、OI、taker 主动买卖、基差、盘口流动性和多空账户/仓位比。

3. `Orion持仓异动席`
   - 只有用户提供 Orion 截图/数据，或明确要求浏览 Orion 时才启用。
   - 如果没有真实 Orion 证据，必须写：`Orion席位：未调用/无真实数据`。
   - 不能把 Binance API 的结果叫 Orion。

4. `锁妖塔技术共识席`
   - 有直接覆盖就用直接结果。
   - 没有覆盖时，使用锁妖塔方法论代理，不机械弃权。

5. `Final Chair`
   - 汇总各席位。
   - 解释分歧。
   - 必须输出开多计划或开空计划；如果方向清楚但位置不好，执行必须保持等触发。

### 美股席位

默认顺序：

1. `Serenity供应链/卡点席`
   - 判断是真卡点还是伪叙事。
   - 不自动看多 AI 相关股票。
   - 可以投偏多、偏空、低置信偏多或低置信偏空；适用性不足时先标注适用性，再交给事实/估值和技术席继续投票。

2. `事实与估值席`
   - 检查当前市场价格、市值、财报、指引、订单、客户、债务、稀释和估值。
   - 标注证据为：已证实、管理层声称、推断、未核实。

3. `宏观/市场状态席`
   - 评估利率、美元、流动性、指数宽度、行业轮动和事件风险。
   - 宏观不是最终答案，只是影响仓位和时机的权重。

4. `技术/执行席`
   - 判断趋势、位置、关键位、失效位和执行质量。

5. `Final Chair`
   - 输出开多计划或开空计划，并标记可执行或等触发。

### 输出模式

- `quick`：用于预画交易计划、简单截图、快速榜单筛选。
- `standard`：默认模式，用于单个标的或单张图的完整席位投票。
- `deep`：用于美股、宏观、争议结论、复杂研究或重大决策。

### 目录结构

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

### 安装方式

将仓库复制到 Codex skills 目录：

```powershell
Copy-Item -Recurse . "$env:USERPROFILE\.codex\skills\crypto-trader-refined"
```

然后重启 Codex 或刷新 skills。

### 维护方式

建议先改 GitHub 仓库里的源文件，再同步到本地 Codex skill：

```powershell
$src = "."
$dst = "$env:USERPROFILE\.codex\skills\crypto-trader-refined"
Copy-Item -Recurse -Force "$src\SKILL.md" "$dst\SKILL.md"
Copy-Item -Recurse -Force "$src\agents" "$dst\agents"
Copy-Item -Recurse -Force "$src\references" "$dst\references"
Copy-Item -Recurse -Force "$src\evals" "$dst\evals"
```

修改后运行校验：

```powershell
$env:PYTHONUTF8 = "1"
python "$env:USERPROFILE\.codex\skills\.system\skill-creator\scripts\quick_validate.py" "$dst"
```

如果某条规则是未来不能退化的行为，应同步更新 `evals/regression-cases.md`。

### 示例 Prompt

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

### 回归纪律

`evals/regression-cases.md` 记录了不能退化的行为：

- 榜单不能直接变开单；
- bit浪浪必须先于最终投票发言；
- 锁妖塔不覆盖时使用方法论代理；
- Orion 不能凭空编造；
- Binance 仍是 Binance Futures 的首选来源；
- Serenity 不是永久多头席；
- 宏观不能无因果地覆盖事实。

### 免责声明

本 skill 是研究和决策辅助流程，不执行交易，不保证收益，不构成个性化投资建议。实际交易应自行控制仓位、杠杆和风险。

---

## English Version

### Project Purpose

Valhalla Institutional Skill is a trigger-based, multi-asset, seat-driven trading research workflow for Codex. It is built to analyze:

- Binance Futures crypto pairs;
- US equities and themes such as AI infrastructure, semiconductors, power, cooling, robotics, and optical networking;
- K-line screenshots, gainer lists, and pre-drawn trade plans;
- long/short direction, execution location, invalidation, macro regime, and risk boundaries.

It is not an auto-trading bot, not a continuous monitor, and not a return guarantee. Its purpose is to reduce emotional decision-making by forcing evidence, seat votes, counter-evidence, and execution constraints into the report.

### Core Principles

1. Final direction must choose a long plan or short plan; weak evidence becomes wait-for-trigger, not observe/no-touch.
2. A gainer list is only a screening surface, not a trade signal.
3. Direction is not execution permission.
4. An actionable trade requires direction, trigger, nearby invalidation, and crowding-risk awareness.
5. User preference or trade history is not directional evidence.
6. Orion evidence must come from a real screenshot, browsed page, or user-provided data.
7. US equity analysis requires current facts; otherwise conclusions are capped at research direction.
8. Macro is a weighting factor, not a vague override.

### Standard Workflow

1. **Classify the asset**
   - Binance Futures crypto routes to the Crypto Desk.
   - US equities route to the US Equity Desk.
   - Ambiguous symbols require one explicit assumption or one short clarification.

2. **Classify the input**
   - Gainer list: candidate screening only.
   - Single symbol without chart: directional analysis only.
   - 15m chart: structure and direction.
   - 15m + 5m chart: structure plus execution trigger.
   - Pre-drawn entry/stop/target box: short trade-plan tweet unless full voting is requested.

3. **Run seats in order**
   - Crypto: bit浪浪 -> Binance -> Orion if real evidence exists -> Locktower -> Final Chair.
   - US equities: Serenity -> facts/valuation -> macro/regime -> chart/execution -> Final Chair.

4. **Score both sides**
   - Bullish and bearish cases are evaluated separately.
   - Evidence strength wins; word count does not.

5. **Apply the Actionability Gate**
   - No nearby invalidation means no actionable entry language.
   - A late entry far from trigger is not a clean trade.
   - Shorts against strong movers require rejection, breakdown, or failed retest.
   - Longs after strong moves require continuation, pullback confirmation, or nearby invalidation.

6. **Produce the report**
   - Lead with the conclusion.
   - Show seat votes.
   - Show strongest evidence and strongest counter-evidence.
   - State invalidation and next data needed.

### Crypto Desk

Default order:

1. `bit浪浪 execution seat`
   - Reads 15m structure first, then 5m trigger.
   - Must speak before final voting.
   - Votes strong long, long, long-wait-trigger, short-wait-trigger, short, or strong short.

2. `Binance official flow seat`
   - Uses Binance Futures official public data as the preferred source.
   - Covers funding, OI, taker pressure, basis, liquidity, and positioning.

3. `Orion positioning seat`
   - Runs only when real Orion screenshots/data/pages are available.
   - Must say `Orion seat: not called/no real data` when unavailable.
   - Never labels Binance API output as Orion.

4. `Locktower technical consensus`
   - Uses direct Locktower output when available.
   - Uses methodology proxy for unsupported symbols instead of mechanically abstaining.

5. `Final Chair`
   - Combines all seats, explains disagreements, and caps execution when location is poor.

### US Equity Desk

Default order:

1. `Serenity bottleneck seat`
   - Tests whether the story is a real supply-chain bottleneck or only a hot narrative.
   - Can vote bullish, bearish, low-confidence bullish, or low-confidence bearish.

2. `Facts and valuation seat`
   - Checks current price, market cap, filings, earnings, guidance, backlog, customers, debt, dilution, and valuation.
   - Labels evidence as verified, management-claimed, inferred, or unverified.

3. `Macro/regime seat`
   - Assesses rates, dollar, liquidity, market breadth, sector rotation, and event risk.

4. `Chart/execution seat`
   - Separates thesis from timing, key levels, invalidation, and execution quality.

5. `Final Chair`
   - Outputs a long plan or short plan with executable/wait-for-trigger status.

### Output Modes

- `quick`: pre-drawn trade plans, simple screenshots, and fast ranking.
- `standard`: default one-symbol or one-chart seat voting.
- `deep`: US equities, macro, disputed conclusions, or complex research.

### Installation

Copy the repository into the Codex skills directory:

```powershell
Copy-Item -Recurse . "$env:USERPROFILE\.codex\skills\crypto-trader-refined"
```

Restart Codex or reload skills.

### Maintenance

Edit the repository source first, then sync to the local Codex skill directory:

```powershell
$src = "."
$dst = "$env:USERPROFILE\.codex\skills\crypto-trader-refined"
Copy-Item -Recurse -Force "$src\SKILL.md" "$dst\SKILL.md"
Copy-Item -Recurse -Force "$src\agents" "$dst\agents"
Copy-Item -Recurse -Force "$src\references" "$dst\references"
Copy-Item -Recurse -Force "$src\evals" "$dst\evals"
```

Validate after changes:

```powershell
$env:PYTHONUTF8 = "1"
python "$env:USERPROFILE\.codex\skills\.system\skill-creator\scripts\quick_validate.py" "$dst"
```

### Disclaimer

This skill is a research and decision-support workflow. It does not execute trades, guarantee returns, or provide personalized financial advice. Use independent judgment, position sizing, and risk controls.
