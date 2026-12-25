# Exchange Data (Spot & Perps)

Normalized historical spot and perpetuals market data over HTTP.

Spot endpoints live under `/v1/spot/*` and perpetuals endpoints live under `/v2/perps/*`. Legacy Solana onchain spot endpoints remain under [Spot Markets](spot-markets.md).

## What data is available

| Data | What it shows | Scope | Path suffix |
| --- | --- | --- | --- |
| Sources | Published sources with status manifests in the window | Spot, Perps | `sources` |
| Markets | Native symbols available for a source | Spot, Perps | `markets` |
| Coverage | Per-part status, row count, availability bounds, and gaps | Spot, Perps | `coverage` |
| Trades | Individual trade prints | Spot, Perps | `trades` |
| Aggregate trades | Venue-aggregated trade prints | Spot, Perps | `agg-trades` |
| BBO | Best bid and offer updates | Spot, Perps | `bbo` |
| Book | Normalized order book events | Spot, Perps | `book` |
| Depth | Reconstructed order book at `at_ns` (`levels` 1 to 1,000, default 20) | Spot, Perps | `depth` |
| Depth samples | Best-first ladders, cumulative sizes, and liquidity bands per UTC second | Spot, Perps | `depth-samples` |
| Candles | OHLCV from trade prints (`step`: `1ms`–`999ms` or standard bar steps, default `1m`) | Spot, Perps | `candles` |
| Instruments | Instrument metadata and cross-source canonical discovery | Spot, Perps | `instruments` |
| Stats | Venue stats (open interest, volume, mark/index prices) | Spot, Perps | `stats` |
| Status | Hourly publication and gap status | Spot, Perps | `status` |
| Funding | Perpetual funding rates | Perps only (`/v2/perps/`) | `funding` |
| Liquidations | Perpetual liquidation events | Perps only (`/v2/perps/`) | `liquidations` |

## Get the data

Every request sends your API key in the `X-API-Key` header (see [Access](README.md#access)).

```sh
# Spot trades (Coinbase BTC-USD)
curl -G "https://api.termina.technology/v1/spot/trades" -H "X-API-Key: $DATA_API_KEY" \
  -d source=coinbase -d symbol=BTC-USD \
  -d start_ns=1797350400000000000 -d end_ns=1797354000000000000 -d limit=100

# Perpetuals depth snapshot (Hyperliquid BTC)
curl -G "https://api.termina.technology/v2/perps/depth" -H "X-API-Key: $DATA_API_KEY" \
  -d source=hyperliquid -d symbol=BTC \
  -d at_ns=1797609664000000000 -d levels=10

# Perpetuals funding rates
curl -G "https://api.termina.technology/v2/perps/funding" -H "X-API-Key: $DATA_API_KEY" \
  -d source=hyperliquid -d symbol=BTC \
  -d start_ns=1797350400000000000 -d end_ns=1797354000000000000
```

## Query rules

- **Segment is inferred from the path.** `/v1/spot/*` queries spot data and `/v2/perps/*` queries perpetuals data. Passing a conflicting `market` parameter returns `400`.
- **Single-source vs. cross-source queries.** Pass `source` and the venue's exact `symbol` (e.g. `BTC-USD` on Coinbase spot, `BTC` on Hyperliquid perps). Data endpoints and `instruments` also accept canonical selectors (`base`, `quote`, `kind`, `contract_type`, and comma-separated `sources`) without requiring `source`, returning per-venue rows tagged with `source`, `market`, and `symbol`.
- **Windows.** Except for `depth` (which takes `at_ns`), pass a half-open interval `[start_ns, end_ns)` in Unix nanoseconds of up to 24 hours.
- **Clocks (`trades` and `candles`).** The default clock is `availability` (`recv_ns + hold_ns`). Pass `clock=exchange` with `availability_start_ns` and `availability_end_ns` (up to 24 hours) to window by exchange timestamp. Both clocks accept an inclusive RFC 3339 `as_of` cutoff.
- **Completeness.** Each JSON page includes `rows`, `missing_hours_ms`, `incomplete_hours_ms`, and an optional `next` cursor (pass as `after`). Pass `require_complete=true` on data endpoints to reject incomplete or missing hours with `409`.
- **Discovery and coverage.** On `markets` and `coverage`, `table` defaults to `trades` (use stored table names such as `agg_trades`; `funding` and `liquidations` are accepted only under `/v2/perps/`).

<details>

<summary>Millisecond candles example</summary>

```sh
curl -G "https://api.termina.technology/v1/spot/candles" -H "X-API-Key: $DATA_API_KEY" \
  -d source=coinbase -d symbol=BTC-USD -d step=1ms \
  -d start_ns=1797609700000000000 -d end_ns=1797609710000000000
```

</details>
