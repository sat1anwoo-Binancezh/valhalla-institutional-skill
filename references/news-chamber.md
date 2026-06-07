# News Chamber

Legacy/optional catalyst chamber. Do not use this as a default Valhalla voting seat.

Use **OpenNews 6551** only when the user explicitly asks for news/OpenNews/6551, or when an extreme move cannot be explained by chart, Binance flow, Orion, or market context.

Use the local trigger-based fallback when the user wants to avoid spending quota or when `OPENNEWS_TOKEN` is unavailable:

`C:\Users\Lenovo\Documents\Codex\2026-05-14\vida-api\open_news_lite.py`

This fallback is not a monitor. It runs once against the user-provided symbols, fetches public sources, votes, and exits.

Project skill path:

`C:\Users\Lenovo\Documents\Codex\2026-05-14\vida-api\.agents\skills\opennews`

OpenNews requires:

`OPENNEWS_TOKEN`

If the token is missing, do not call 6551. Use `open_news_lite.py` for trigger-based news voting unless the user explicitly requires 6551.

## Local Trigger Fallback

Run from `C:\Users\Lenovo\Documents\Codex\2026-05-14\vida-api`:

```powershell
$env:PYTHONIOENCODING='utf-8'; python .\open_news_lite.py AIGENSYNUSDT MLNUSDT DODOXUSDT --alias AIGENSYN=Gensyn --price-change AIGENSYN=75.42
```

Inputs:
- symbols as Binance Futures pairs;
- optional `--alias SYMBOL=alias1,alias2` for obscure tokens;
- optional `--price-change SYMBOL=percent` to penalize weak-news large rallies.

Outputs:
- potential/narrative ranking;
- bubble/void ranking;
- per-symbol vote;
- matched public news and Binance announcements.

## OpenNews Calls

Primary endpoint:

```powershell
curl -s -X POST "https://ai.6551.io/open/news_search" `
  -H "Authorization: Bearer $env:OPENNEWS_TOKEN" `
  -H "Content-Type: application/json" `
  -d '{"coins":["BTC"],"limit":10,"page":1}'
```

Latest market news:

```powershell
curl -s -X POST "https://ai.6551.io/open/news_search" `
  -H "Authorization: Bearer $env:OPENNEWS_TOKEN" `
  -H "Content-Type: application/json" `
  -d '{"limit":20,"page":1,"hasCoin":true}'
```

For obscure Binance Futures symbols, search both coin and keyword:

```powershell
curl -s -X POST "https://ai.6551.io/open/news_search" `
  -H "Authorization: Bearer $env:OPENNEWS_TOKEN" `
  -H "Content-Type: application/json" `
  -d '{"q":"AIGENSYN OR Gensyn","limit":20,"page":1}'
```

Read:
- `text`
- `newsType`
- `engineType`
- `coins`
- `aiRating.score`
- `aiRating.signal`
- `aiRating.summary`
- `ts`
- `link`

## Voting

Use OpenNews articles as six qualitative voting seats. Each seat can vote:

- `bullish`
- `bearish`
- `mixed`
- `unavailable`

Do not force a source-level vote when the source is inaccessible, stale, or irrelevant. However, the Final Chair must convert the news chamber into a low-confidence long/short contribution when producing the overall result.

## Six News Seats

1. **OpenNews AI signal**
   - Use `aiRating.signal`, `score`, and `grade`.
   - High-score long/short articles carry the most weight.

2. **Recent news clustering**
   - Use multiple OpenNews results for the same coin/keyword.
   - Role: detect media clustering, repeated headlines, and whether narrative is accelerating or fading.

3. **Exchange announcements**
   - Use OpenNews results tagged as listing/exchange/news when available.
   - Role: identify listings, perps, earn/launchpool, trading campaigns, delisting warnings, deposit/withdrawal changes.

4. **Official project sources**
   - Use OpenNews links/summaries when they point to official project updates; otherwise mark mixed/unavailable.
   - Role: verify whether the catalyst is real project progress or just secondary-media amplification.

5. **Event calendar**
   - Use OpenNews event-like articles, unlock/listing/date-driven items.
   - Role: identify pre-event hype, post-event sell-the-news risk, unlock pressure, conferences, mainnet/product dates.

6. **Social/KOL narrative**
   - Use OpenNews meme/social/market engine types and article text for narrative crowding.
   - Role: identify crowded narratives, reflexive attention, influencer pile-on, or anti-consensus opportunities.

## Voting Guidance

Vote `bullish` when:
- catalyst is fresh, primary-source verified, not obviously priced in;
- announcement expands access/liquidity or confirms real adoption;
- news volume is rising with improving fundamentals.

Vote `bearish` when:
- move looks like sell-the-news after a known event;
- secondary media repeats old news after price already ran;
- exchange/campaign/liquidity catalyst is temporary;
- official sources do not support the market narrative;
- social hype is crowded and fundamentals are weak.

Vote `mixed` when:
- news exists but does not clearly alter supply/demand;
- evidence is mixed;
- catalyst is real but already obvious and not enough for direction.

Vote `unavailable` when:
- source cannot be accessed;
- source has no relevant data for the token/timeframe;
- the user asks for a historical claim that a real-time-only feed cannot answer.

## Report Format

Summarize as:

```text
新闻/催化席位：BULL x / BEAR x / MIXED x / UNAVAILABLE x
- 实时新闻：
- 近期新闻聚合：
- 交易所公告：
- 官方项目源：
- 事件日历：
- 社交/KOL叙事：
```

The News Chamber is not a replacement for price/positioning analysis and is not part of the default vote. It answers "what story is driving the market, and is that story durable?"
