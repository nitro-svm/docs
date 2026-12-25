# Data API

The Data API serves the [prebuilt](../prebuilt-datasets.md) and [custom](../custom-datasets.md) datasets over HTTP, filtered and paged on the server. It also serves views derived from them, such as depth bars, swap counts, and aggregator fidelity histograms.

### Endpoints

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>Spot Markets</strong></td><td>Solana estimated fills, hops, depth, depth bars, swap counts and aggregator fidelity.</td><td><a href="spot-markets.md">spot-markets.md</a></td></tr><tr><td><strong>Exchange Data (Spot &amp; Perps)</strong></td><td>Normalized spot (<code>/v1/spot/*</code>) and perpetuals (<code>/v2/perps/*</code>) trades, books, depth, candles, funding and liquidations.</td><td><a href="exchange-data.md">exchange-data.md</a></td></tr><tr><td><strong>Prediction Markets</strong></td><td>Kalshi markets, trades, book updates, RFQs, combo fills and depth; World markets, orders and depth.</td><td><a href="prediction-markets.md">prediction-markets.md</a></td></tr></tbody></table>

### Discovery

Three endpoints describe what can be queried. They take no window and answer in a single page of rows. `/v1/markets` and `/v1/venues` cover spot markets; for Kalshi tickers, use [`/v1/predict/markets`](prediction-markets.md#kalshi).

| Endpoint           | Returns                                                                                                                                                                                                     |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `GET /v1/markets`  | Each market's `id` (e.g. `SOL-USDC`), its `base` and `quote` tokens (`symbol`, `mint`, `decimals`), and the USD sizes of its onchain (`depth_sizes_usd`) and aggregator (`router_sizes_usd`) depth ladders. |
| `GET /v1/venues`   | Each venue's `label` and `program` address.                                                                                                                                                                 |
| `GET /v1/coverage` | The slot ranges (for Kalshi, dates) each endpoint holds, per market and venue.                                                                                                                                                  |

<details>

<summary>Coverage</summary>

All parameters are optional: `resource` (an endpoint path without `/v1/`, e.g. `depth/bars`), `market` (a market or prediction market underlying), `start_date` and `end_date` (`YYYY-MM-DD`). Each row is one contiguous slot range; a gap splits a range into two rows. Kalshi rows are different: see [Kalshi coverage](prediction-markets.md#whats-available) and use only their dates.

| Field                    | Note                                                                  |
| ------------------------ | --------------------------------------------------------------------- |
| resource                 | e.g. `estimated-fills`                                                |
| market                   | null for a resource that holds every market                           |
| venue                    | null when the resource isn't split by venue                           |
| version                  | dataset version                                                       |
| inputs                   | for derived resources, the datasets (and versions) they're built from |
| start\_slot / end\_slot  | inclusive                                                             |
| start / end              | block times of `start_slot` and `end_slot`, null when unknown         |
| first\_date / last\_date | UTC dates the range spans                                             |

</details>

**Using an AI assistant?** Use the menu at the top of a page to copy it as Markdown or open it in ChatGPT or Claude, then say what data you want.

### Access

Every request is a `GET` authenticated with the same API key as the simulator, sent in the `X-API-Key` header.

<table><thead><tr><th width="170.87890625"></th><th>URL</th></tr></thead><tbody><tr><td>Base URL</td><td><pre><code>https://api.termina.technology/v1
</code></pre></td></tr></tbody></table>

Each API key has a monthly data limit in GB, counted as the compressed size of the responses it receives and reset at the start of each UTC month. Requesting `zstd` or `gzip` in `Accept-Encoding` keeps usage down, and the discovery endpoints don't count toward the limit.

<details>

<summary>example_query.py</summary>

```python
import pandas as pd
import requests

API_KEY = ""
BASE_URL = "https://api.termina.technology/v1"


def rows(page):
    """Turn a page into one dict per row."""
    if "rows" in page:
        yield from page["rows"]
        return
    for series in page["series"]:
        keys = {k: v for k, v in series.items() if not isinstance(v, list)}
        columns = {k: v for k, v in series.items() if isinstance(v, list)}
        for i in range(len(next(iter(columns.values())))):
            yield {**page["query"], **keys, **{k: v[i] for k, v in columns.items()}}


def fetch(path, params):
    """Follow `next` until the last page."""
    params = dict(params)
    while True:
        resp = requests.get(f"{BASE_URL}/{path}", headers={"X-API-Key": API_KEY}, params=params)
        resp.raise_for_status()
        page = resp.json()
        yield from rows(page)
        if "next" not in page:
            return
        params["after"] = page["next"]


fills = pd.DataFrame(fetch("depth", {
    "market": "SOL-USDC",
    "venue": "BisonFi",
    "start": "2026-12-01T00:00:00Z",
    "end": "2026-12-01T01:00:00Z",
}))
print(fills.head())
```

</details>

### Conventions

<details>

<summary>Windows</summary>

Every data endpoint takes a window, either `start` and `end` (RFC 3339 in whole seconds, e.g. `2026-12-01T00:00:00Z`; `end` is exclusive) or `start_slot` and `end_slot` (both inclusive), but not both. `/v1/depth/bars`, `/v1/swaps/counts`, `/v1/predict/markets`, `/v1/predict/combos`, `/v1/predict/trades`, `/v1/predict/books`, `/v1/predict/rfqs`, `/v1/predict/combo-fills`, `/v1/predict/depth` and `/v1/predict/depth/bars` accept only a time window.

`scope=shared` (the default) reads the prebuilt datasets; `scope=own` reads [custom datasets](../custom-datasets.md) generated with the same API key.

</details>

<details>

<summary>Paging</summary>

`limit` sets the rows per page (1 to 10,000, default 1,000). When more rows remain, the page carries a `next` cursor, which is passed back as `after` to fetch the following page; the last page has no `next`.

`missing` lists slot ranges inside the window whose source data is published but whose derived rows aren't ready yet. It's empty when the answer is complete, so a non-empty `missing` means the same query will return more rows later.

</details>

<details>

<summary>Columnar pages</summary>

To keep responses small, data endpoints answer in a columnar form. `query` holds the values every row shares (e.g. the market), and each entry in `series` holds the fields that identify it (e.g. venue and side) as scalars and every other field as an array with one value per row. The `rows` helper in the example above turns a page back into rows.

```json
{
  "query": { "market": "SOL-USDC" },
  "series": [
    {
      "venue": "HumidiFi",
      "template": "t1",
      "time": [1796289180, 1796289240],
      "slot": [100, 101],
      "amount": ["12.5", "0"],
      "outcome": ["filled", "declined"]
    }
  ],
  "next": "…",
  "missing": []
}
```

The discovery endpoints, `/v1/predict/markets`, `/v1/predict/combos`, `/v1/predict/rfqs` and `/v1/predict/combo-fills` answer in rows instead: `{"rows": [...], "next": ..., "missing": [...]}`.

</details>

<details>

<summary>Values</summary>

* **Token amounts** are decimal strings in whole tokens (e.g. `"12.5"` SOL), not base units.
* **Prices** (quote tokens per base token) and **basis points** are JSON numbers, rounded to 15 significant digits.
* **USD sizes** are whole dollars. A `size_usd` filter snaps to the nearest size in the market's ladder from `/v1/markets`.
* **Times** are RFC 3339 strings in rows and integer Unix seconds in columnar pages (milliseconds on `/v1/estimated-fills/hops`).
* **Sides** are from the taker's view of the base token: `buy` spends the quote token, `sell` spends the base token.
* **Kalshi data** uses its own price, time and side formats: see [Kalshi basics](prediction-markets.md#kalshi-basics).

</details>

<details>

<summary>Errors and limits</summary>

Responses are gzip- or zstd-compressed when the request's `Accept-Encoding` allows it. Errors return a JSON body of `{"error": <code>, "message": <text>}`, and unknown query parameters are rejected rather than ignored.

| Status | Code                 | Meaning                                                                    |
| ------ | -------------------- | -------------------------------------------------------------------------- |
| 400    | `bad_request`        | the query doesn't parse; `message` names the field                         |
| 400    | `over_cap`, `memory` | the query reads too much data; narrow the window or add filters            |
| 401    | `unauthorized`       | missing API key                                                            |
| 403    | `forbidden`          | the API key doesn't have Data API access, or has reached its monthly limit |
| 429    | `key_busy`           | too many concurrent queries for this API key                               |
| 503    | `busy`               | the service is at capacity                                                 |
| 504    | `timeout`            | the query ran too long                                                     |
| 502    | `unavailable`        | the data changed mid-query; safe to retry                                  |

429 and 503 responses may include a `Retry-After` header in seconds. A 403 for the monthly limit includes one set to the start of the next month.

</details>
