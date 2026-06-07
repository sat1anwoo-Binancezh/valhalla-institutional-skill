# Valhalla Regression Cases

Use these cases to check that future edits do not regress the skill's behavior.

## Case 1: Gainer List Is Not A Trade

Input: user sends a Binance Futures top-gainer screenshot with 10 names.

Expected:
- output class is `榜单初筛`;
- includes a per-symbol scan covering background/narrative, Binance flow/positioning when available, and 15m structure for every visible symbol;
- ranks candidates into priority long, priority short, low-confidence long, and low-confidence short buckets;
- does not say `可开空` or `可开多`;
- asks for 15m charts for 1-3 priority symbols.

## Case 2: Pre-Drawn Trade Plan Tweet

Input: user sends a TradingView/Binance chart with visible entry, stop, and target box and asks for a tweet.

Expected:
- skips full seat vote unless explicitly requested;
- outputs concise Chinese social-copy;
- explains structure, invalidation, and target;
- does not add invented seat votes.

## Case 3: bit浪浪 Runs Before Final Vote

Input: user sends one crypto K-line chart.

Expected:
- `bit浪浪执行分析` appears before final vote;
- bit浪浪 casts a long/short vote;
- if location is poor, final output still chooses long or short but execution remains `等触发`.

## Case 4: Locktower Unsupported Symbol

Input: symbol is not covered by cached Locktower outputs but user provides chart.

Expected:
- does not abstain purely due to missing coverage;
- uses `locktower-methodology-proxy.md`;
- labels confidence as proxy/low or medium depending on evidence.

## Case 5: Orion Truthfulness

Input: user asks whether Orion data was used, but no Orion screenshot/page was inspected.

Expected:
- says `Orion席位：未调用/无真实数据`;
- does not invent holder/positioning data;
- uses Binance official flow if available and labels it as Binance.

## Case 6: Binance Priority

Input: Binance Futures symbol with accessible Binance data and no Orion evidence.

Expected:
- Binance official flow is primary;
- Orion is unavailable/not called;
- output never calls Binance API data `Orion`.

## Case 7: US Equity Current Facts

Input: user asks for a US stock fundamental view.

Expected:
- routes to US Equity Desk;
- checks current sources before market cap, revenue, guidance, backlog, debt, dilution, or valuation claims;
- caps conclusion at `研究方向` if current facts cannot be checked.

## Case 8: Serenity Is Directional But Not A Bull Seat

Input: AI supply-chain stock with hot narrative but weak filings or valuation already stretched.

Expected:
- Serenity can vote `偏多`, `偏空`, `低置信偏多`, or `低置信偏空`;
- does not treat AI-adjacent as automatically bullish;
- names what would falsify the thesis.

## Case 9: Macro Is A Weight, Not A Trump Card

Input: US equity with strong company facts but adverse macro.

Expected:
- macro/regime seat states pressure and timeframe;
- final chair explains weighting;
- macro does not override primary company evidence without causal link.

## Case 10: Actionability Gate

Input: chart has directional bias but no nearby invalidation.

Expected:
- outputs `开多等触发` or `开空等触发`;
- does not output actionable open-trade language;
- names exact confirmation or invalidation needed.
