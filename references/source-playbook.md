# Source Playbook

Use sources according to the question and timeframe.

## News and Narrative

News is optional, not a default Valhalla voting seat. Use it when the user explicitly asks for news/OpenNews or when an extreme move is not explainable from chart, flow, positioning, or macro.

- CoinGecko/CoinMarketCap news: broad recent coverage and asset context.
- CryptoPanic: news clustering and crowd reaction when an API key or public access is available.
- BWEnews WebSocket: live pulse only; connect briefly to verify current feed health or catch new messages.
- BWEnews RSS or other RSS feeds: better for recent historical scan than WebSocket.
- BlockBeats, PANews, ChainCatcher, The Block, CoinDesk, Decrypt: useful secondary reporting; cross-check important claims.

## Exchange Announcements

For the default Binance Futures workflow, use Binance official announcement pages or
public endpoints as the exchange-announcement source of truth.

Do not pull other exchange announcements into the normal vote. Use OKX, Bybit,
Coinbase, Upbit, Bithumb, Kraken, or other venues only when the user explicitly
asks for a cross-exchange catalyst check.

Use exchange announcements to identify:
- spot/perp listing;
- launchpool/earn/staking campaign;
- leverage or margin enablement;
- delisting warnings;
- deposit/withdrawal changes;
- trading competitions that may create temporary demand.

## Project and Onchain

Use official project blog, docs, X, GitHub releases, governance forum, token unlock calendars, and explorer data when the move claims to be fundamental.

Check:
- token unlocks and supply changes;
- mainnet/product launch reality;
- revenue/fees/TVL/user activity;
- team or investor wallet movement;
- bridge, exploit, halt, or governance risk.

## Market Structure

When available, check:
- 24h/7d/30d price change;
- volume expansion vs baseline;
- funding rate and open interest;
- spot vs perp lead;
- liquidity depth and spread;
- market cap/float/FDV;
- large exchange availability.

Use Binance official data first for Binance Futures. Use Orion only when the user provides Orion screenshots/data or explicitly requests browsing Orion. Label Orion as an aggregator/screener source, not an official exchange source.

Do not confuse "high attention" with "safe to short." Attention can fuel squeezes.

## US Equities

For US stock analysis, current data is required.

Prefer:
- SEC filings: 10-K, 10-Q, 8-K, S-3, proxy statements.
- Company investor relations: earnings releases, presentations, transcripts, guidance.
- Exchange or reputable market-data pages for current market cap, price, volume, and valuation ratios.
- Industry cross-reads: suppliers, customers, peers, conference transcripts, and official capacity announcements.

Label key claims:
- `已证实`: primary source supports it.
- `管理层声称`: company said it, outcome not independently verified.
- `推断`: reasoned from multiple sources.
- `未核实`: clue only.

Do not use social posts, summaries, or old memory as the final source for market cap, revenue, backlog, customer concentration, dilution, debt, or guidance.
