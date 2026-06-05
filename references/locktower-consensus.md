# Locktower Consensus

The canonical clean Locktower project is deployed at:

`C:\Users\Lenovo\shared\materials\crypto_traders_distill`

Use Python 3.9:

`C:\Users\Lenovo\AppData\Local\Programs\Python\Python39\python.exe`

## Run Command

From the project root:

```powershell
$env:PYTHONIOENCODING='utf-8'; & 'C:\Users\Lenovo\AppData\Local\Programs\Python\Python39\python.exe' .\quant_factors\run_consensus.py BTCUSDT --no-open
```

Replace `BTCUSDT` with `ETHUSDT`, `SOLUSDT`, or `DOGEUSDT` when needed.

## Locktower Internal Blocks

Locktower contains:

- 99 KOL/trader profile votes.
- 87 factor evaluators.

Do not mix these with the external desk seats. The full desk also includes:

- Binance official flow seat.
- bit浪浪 execution seat.
- final chair vote.
- optional news/catalyst check when explicitly requested or when a move is extreme and unexplained.

Avoid claiming one fixed total seat count. KOL profiles, factors, flow sub-signals, and discretionary seats are not statistically independent.

## Outputs To Read

`quant_factors/consensus_snapshot.json` contains:

- `symbol`
- `date`
- `price`
- `firing_factors`
- `consensus.equal_weight`
- `consensus.trust_adjusted`
- `by_school`
- `traders`

For BTC, the HTML renderer may also write:

`quant_factors/consensus_snapshot.html`

The renderer is currently BTC-specific. For non-BTC supported symbols, use the JSON snapshot.

## Coverage Limits

Direct Locktower OHLC voting currently works for cached symbols:

- `BTCUSDT`
- `ETHUSDT`
- `SOLUSDT`
- `DOGEUSDT`

For other pairs, do not abstain. Use `locktower-methodology-proxy.md` to cast a transferable technical-analysis proxy vote from K-line patterns, Binance Futures fields, and the user's screenshot. Label it as proxy methodology rather than direct cached backtest output.

## Interpretation

Read Locktower as technical consensus, not final execution permission.

- KOL votes are style/profile simulations.
- Factor votes are lower-level technical signals.
- Trust-adjusted bias is usually more important than raw equal-weight vote.
- Final execution quality still depends on flow, bit浪浪 trigger quality, invalidation distance, and squeeze risk.
