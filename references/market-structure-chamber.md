# Binance Official Flow Chamber

This is the Binance Futures official flow/positioning seat. Do not create a second separate Binance-derived vote from the same data.

Script:
`C:\Users\Lenovo\shared\materials\crypto_traders_distill\quant_factors\market_structure_chamber.py`

Python:
`C:\Users\Lenovo\AppData\Local\Programs\Python\Python39\python.exe`

Run from `C:\Users\Lenovo\shared\materials\crypto_traders_distill`:

```powershell
$env:PYTHONIOENCODING='utf-8'; & 'C:\Users\Lenovo\AppData\Local\Programs\Python\Python39\python.exe' .\quant_factors\market_structure_chamber.py BTCUSDT
```

The script writes:
`market_structure_<symbol>.json`

## Source Priority

For Binance Futures symbols:

1. **Binance Futures official public API** is the preferred source of truth.
2. **Orion Terminal** is handled by `orion-positioning-seat.md`, not by this seat.
3. If Binance API is blocked or unavailable, mark this Binance seat `unavailable` and report the error.

Never call local Binance API output `Orion`.

Known failure mode:
- Binance may return `HTTP 418` or time out from the current network/IP.
- In that case, report `Binance official flow unavailable`, then run Orion only if real Orion evidence is available.

## Eight Sub-Signals

1. **Trend/momentum**
   - Recent 1h futures klines.
   - Directional if 4h/24h momentum is clear.

2. **Volume pressure**
   - Recent 4h quote volume versus prior baseline.
   - Shows whether the move has participation.

3. **Funding/crowding**
   - Positive extreme funding: long crowding, squeeze-down risk.
   - Negative extreme funding: short crowding, squeeze-up risk.

4. **Open interest**
   - Rising OI with price direction can confirm fresh positioning.
   - Falling OI often signals deleveraging rather than new conviction.

5. **Basis/premium**
   - Mark price versus index price.
   - Stretched premium/discount flags local perp crowding.

6. **Orderbook/liquidity**
   - Top-book bid/ask notional imbalance.
   - Weak timing signal; do not overweight it alone.

7. **Taker flow**
   - Binance Futures taker buy/sell volume ratio.
   - Shows aggressive buyer/seller control.

8. **Positioning ratio**
   - Global long/short account ratio.
   - Top-trader long/short position ratio.
   - Treat as crowding only when funding confirms the same direction.

## Output Fields

Read:
- `source`
- `status`
- `summary`
- `lean`
- `directional_score`
- `votes`
- `raw_metrics`
- `errors`

Each vote contains:
- `seat`
- `vote`: `bullish`, `bearish`, `neutral`, or `unavailable`
- `confidence`
- `reason`
- `metrics`

If the raw script returns `neutral`, treat it as `low-information flow`, not as a final direction. The Final Chair must still choose the better long/short side using price structure, crowding, and other seats, then reduce confidence or set execution to `等触发`.

## Interpretation

This seat answers:

`Is the live Binance derivatives market supporting, rejecting, or crowding the directional thesis?`

It is a timing/crowding seat, not a complete trading system. Combine it with Orion when available, Locktower, bit浪浪, and the final chair vote.
