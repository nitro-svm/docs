# Prediction Markets

Kalshi and World prediction market data over HTTP. World markets trade onchain on Solana.

## What data is available

| Data         | What it shows                                                   | Sources       | Endpoint                  |
| ------------ | --------------------------------------------------------------- | ------------- | ------------------------- |
| Markets      | the markets and results (Kalshi also has status)                | Kalshi, World | `/v1/predict/markets`     |
| Combos       | combos (parlays) and the markets inside them                    | Kalshi        | `/v1/predict/combos`      |
| Trades       | price, size, side and time of each trade                        | Kalshi        | `/v1/predict/trades`      |
| Book updates | order book changes, not full snapshots                          | Kalshi        | `/v1/predict/books`       |
| RFQs         | requests for quotes being created and deleted, not the quotes   | Kalshi        | `/v1/predict/rfqs`        |
| Combo fills  | each combo trade, with its legs and the RFQ it likely came from | Kalshi        | `/v1/predict/combo-fills` |
| Orders       | onchain orders, with each maker's quote                         | World         | `/v1/predict/orders`      |
| Depth        | average price for trading a given amount                        | Kalshi, World | `/v1/predict/depth`       |
| Depth bars   | depth by time interval                                          | Kalshi, World | `/v1/predict/depth/bars`  |

## How much data there is <a href="#whats-available" id="whats-available"></a>

See the current dates for each Kalshi and World dataset at [dashboard.termina.technology/availability](https://dashboard.termina.technology/availability). Combo fills are not on that page yet. You can also query the dates, including for combo fills.

For Kalshi, `/v1/coverage?resource=predict/trades` (or `predict/books`, `predict/rfqs`, `predict/combos`, `predict/combo-fills`, `predict/depth`, `predict/depth/bars`) shows which dates have data.

* Keep the rows with `venue` equal to `kalshi` and read `first_date` and `last_date`. Ignore their other range fields.
* For trades, book updates, depth and depth bars there is one row per family, and the family is in the `market` field.
* A listed date can be only partly filled, and the two dates don't show gaps in between.
* Coverage does not list Kalshi markets for `predict/markets`, and its `market` filter does not accept a ticker.

For World, `/v1/coverage?resource=predict/markets` lists the underlyings that are available.

## Accuracy and limits

* **Book updates are changes only.** A full book can't be rebuilt from them, so use Depth for prices.
* **Kalshi depth is calculated from the full order book, without fees.** New rows appear only when the book changes. If a `standard` market's book empties completely, older rows can show orders that are gone.
* **Kalshi market `status` may lag.** It is not live.
* **The RFQ on a combo fill is inferred** from timing and size. It is not a link that Kalshi provides.
* **`missing` is always empty** on Kalshi's combos, combo fills, trades, books, RFQ, depth and depth bars endpoints, and on World depth bars. An empty result does not prove that nothing happened.

## Get the data

**With an AI assistant:** use the menu at the top of this page to copy it as Markdown or open it in ChatGPT or Claude, then say what data you want.

**With code:**

1. **Get an API key.** Sign in at [dashboard.termina.technology](https://dashboard.termina.technology/login) and create a key. Keys created there have Data API access. Every request sends the key in the `X-API-Key` header (see [Access](README.md#access)).
2. **Install the libraries:** `pip install pandas requests`
3. **Run the example.** Set your key and run it. It prints the first trades and book changes of one Kalshi market.

<details>

<summary>Python example</summary>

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


# A Bitcoin price market, over five minutes. Swap in your own ticker and window.
query = {
    "source": "kalshi",
    "market": "KXBTC-26DEC2305-B47150",
    "start": "2026-12-23T09:00:00Z",
    "end": "2026-12-23T09:05:00Z",
    "limit": 10000,
}

# Its trades
trades = pd.DataFrame(fetch("predict/trades", query))
if trades.empty:
    print("no trades in this window")
else:
    trades["time"] = pd.to_datetime(trades["event_time_ns"], unit="ns", utc=True)
    trades[["yes_price", "size"]] = trades[["yes_price", "size"]].astype(float)
    print(trades[["time", "yes_side", "yes_price", "size"]].head())

# Its order book changes (not the full book, see Book Updates)
books = pd.DataFrame(fetch("predict/books", query))
if books.empty:
    print("no book updates in this window")
else:
    print(books[["event_time_ns", "event_kind", "side", "price", "size"]].head())
```

</details>

To find other tickers, use `/v1/predict/markets` (see Markets below). An active market can have thousands of book updates a minute, so start with a short window.

## Kalshi <a href="#kalshi" id="kalshi"></a>

A Kalshi market is a yes-or-no question about an event. A YES contract pays $1 if the answer is yes. The **YES price** is the price of that contract in dollars, from 0 to 1. A market is named by its Kalshi ticker, passed as `market`.

### Kalshi basics <a href="#kalshi-basics" id="kalshi-basics"></a>

* **Always pass `source=kalshi`.**
* **Windows are times only:** `start` (inclusive) and `end` (exclusive), both required, in RFC 3339 whole seconds. Slot windows are refused.
* **`limit` and `after`** page results as described in [Conventions](README.md#conventions).
* **Prices, sizes and dollar amounts are decimal strings** (e.g. `"0.36"`). Convert them before doing math.
* **Timestamps differ by endpoint:** `event_time_ns` is Unix nanoseconds (trades, book updates, RFQs, combo fills, depth), `created_ms` is milliseconds (combos), and `open` / `close` (markets) and `time` (depth bars) are seconds.
* **Sides are on the YES scale:** trades use `yes_side` (`buy` or `sell`), and book updates use `side` (`bid` or `ask`). Depth is different: each row is for one `token` (`yes` or `no`) and `side` (`buy` or `sell`), priced in that token. Combo fills has no `yes_side` or `yes_price`: `exec_price` is the price of `taker_token`, so for `no` the YES price is `1 - exec_price`.
* If a query fails with status 400 or 504, add `print(resp.text)` before `resp.raise_for_status()` in `fetch` to see the error code. For `over_cap`, query fewer days and, on markets, trades, book updates, depth and depth bars, pass `family`. A window shorter than a day doesn't help, because the limit counts whole UTC days. For combo fills, a shorter window does help. For `timeout`, ask for a shorter window. Depth bars can also return `over_cap` when a fixed `step` makes too many bars: use `step=auto`, a wider `step` or a shorter window, or pass `family`, `token`, `side` and `rung` (passing `market` does not help with this limit).

### Fields <a href="#fields" id="fields"></a>

<details>

<summary>Markets</summary>

`GET /v1/predict/markets`, filtered by `source` and `family`

Standard and cover markets that were open during the window, ordered by `open` then `market`. This endpoint answers in rows rather than series. For combos, use Combos below.

Only markets that **opened** between the UTC day before `start` and the end of your window are searched. To find a long-running market, start your window no later than the day after it opened.

Don't pass `underlying`; it does not apply to Kalshi.

| Field                             | Note                                                                            |
| --------------------------------- | ------------------------------------------------------------------------------- |
| source                            | `kalshi`                                                                        |
| family                            | `standard` or `cover`                                                           |
| market                            | Kalshi market ticker                                                            |
| series\_id                        | Kalshi series ticker                                                            |
| title                             | may be null                                                                     |
| status                            | `unopened`, `open`, `paused`, `closed`, `determined` or `settled`; may lag, not live |
| open, close                       | Unix seconds; `close` may be null                                               |
| payout\_yes                       | dollars paid per YES contract, as a string; null if not known                   |
| feed                              | Kalshi's market ID; may be null                                                 |
| cash\_decimals, outcome\_decimals | always 6                                                                        |
| underlying, yes\_mint, no\_mint, cash\_mint, listing\_slot, listing\_tx\_index, determined\_slot, determined\_tx\_index, error | always null |

</details>

<details>

<summary>Combos</summary>

`GET /v1/predict/combos`, filtered by `leg_market` and `combo_market`

One row per leg of each combo **created** during the window. To get all legs of one combo, pass `combo_market` and a window that includes its creation. `leg_market` returns only the matching legs.

Rows are ordered by `leg_market`, `combo_market`, `leg_index`, so group by `combo_market` to reassemble a combo. The list may not include every combo. There is no `family` parameter.

| Field                      | Note                                                  |
| -------------------------- | ----------------------------------------------------- |
| source                     | `kalshi`                                              |
| combo\_market              | the combo's ticker                                    |
| collection\_id             | Kalshi's combo collection ticker; may be null         |
| leg\_index, leg\_count     | position of the leg (from 0), and number of legs      |
| is\_same\_event\_parlay    | true when at least two legs belong to the same event  |
| leg\_market                | the leg's ticker                                      |
| leg\_event\_id             | the leg's Kalshi event ticker; may be null            |
| leg\_side                  | `yes` or `no`                                         |
| created\_ms                | Unix milliseconds                                     |
| leg\_token\_id, push\_payout\_yes | always null                                    |

</details>

<details>

<summary>Trades</summary>

`GET /v1/predict/trades`, filtered by `family` and `market`

Kalshi's trades, one series per source, family and market. The **taker** is the trader whose order filled against one already resting in the book. On Kalshi the taker always buys either the YES or the NO contract. Buying NO is the same as selling YES, so use `yes_side` and `yes_price` to read everything on one YES scale.

| Field                  | Note                                                                |
| ---------------------- | ------------------------------------------------------------------- |
| source, family, market | series key                                                          |
| event\_time\_ns        | trade time                                                          |
| trade\_id              | Kalshi's trade ID                                                   |
| taker\_token           | `yes` or `no`, the contract the taker bought                        |
| taker\_side            | always `buy`                                                        |
| exec\_price            | price paid for `taker_token`                                        |
| yes\_side              | `buy` if the taker bought YES, `sell` if NO                         |
| yes\_price             | the trade on the YES scale (`1 - exec_price` for a NO taker)        |
| size                   | contracts, may be fractional                                        |
| notional               | dollars: `exec_price` × `size`                                      |
| is\_block\_trade       | Kalshi's block trade flag                                           |
| venue\_seq             | Kalshi's message sequence number; may be null                       |
| ingest\_seq, row       | ordering numbers, only useful to break ties                         |
| match\_kind, fee, tx\_ref | always null                                                      |

</details>

<details>

<summary>Book Updates</summary>

`GET /v1/predict/books`, filtered by `family` and `market`

**Changes** to each market's order book, one series per source, family and market. It does not return book snapshots. Price levels that haven't changed since the last reset (or since `start`) are missing, so you can't rebuild the full book, and a best bid, best ask or depth computed from these rows may be wrong. For the price of trading a given dollar amount, use Depth below. Not every market with trades has book updates.

Both sides are priced on the YES scale: a `bid` is an order to buy YES, and an `ask` is an order to buy NO, already shown at its YES price. Don't convert it again.

Apply rows in the order returned. Right around a reset, the order can be slightly off. For a `level` row, set that side and price to `size`, and remove the level when `size` is `"0"`. On any other `event_kind`, discard the levels you hold.

| Field                  | Note                                                                    |
| ---------------------- | ----------------------------------------------------------------------- |
| source, family, market | series key                                                              |
| event\_time\_ns       | time of the change                                                      |
| event\_kind           | `level`: one price level changed. `snapshot_clear`: the book was replaced. `determined_clear`: the book was emptied. `gap_start`: the book is unknown from here until the next `snapshot_clear` |
| side                  | `bid` or `ask`; null unless `level`                                     |
| price                 | YES price; null unless `level`                                          |
| size                  | contracts resting at this price **after** the change; null unless `level` |
| delta                 | signed change in contracts; null unless `level`. Already included in `size` |
| venue\_seq            | Kalshi's book clock; not for detecting gaps (use `gap_start`); may be null                              |
| ingest\_seq, row      | ordering numbers, only useful to break ties                             |

</details>

<details>

<summary>Depth</summary>

`GET /v1/predict/depth`, filtered by `source`, `family`, `market`, `liquidity_source`, `token`, `side` and `rung`

What you would get, and at what average price, if you traded a given dollar amount against the resting orders. It is worked out from the full order book, best price first, without fees. It does not list individual price levels.

`rung` picks the amount: rung `i` is 2^i dollars, from `0` ($1) to `20` ($1,048,576); any other number is rejected. For example, rung `6` is $64. On a buy that is the money you spend; on a sell it is the money you want to get back. Using `query` from the [Python example](#get-the-data):

```python
depth = pd.DataFrame(fetch("predict/depth", {**query, "family": "standard", "token": "yes", "side": "buy", "rung": 6}))
if depth.empty:
    print("no depth rows in this window")
else:
    depth["avg_price"] = depth["avg_price"].astype(float)
    print(depth[["event_time_ns", "fill_status", "out", "avg_price"]].head())
```

**Rows are not written every second.** New rows appear only when the book has changed, at most once a second per market. For the depth at a given moment, take the latest rows at or before it, and start your window early enough to include them. If a `standard` market's book empties completely, no new rows are written, so older rows can show orders that are gone.

One series per source, family, market, liquidity source, token, side and rung. Rows are ordered by series and then time, so a series can continue on the next page. Depth covers `standard` and `combo` markets that have book updates, so not every market with trades has depth.

| Field                                     | Note                                                                 |
| ----------------------------------------- | -------------------------------------------------------------------- |
| source, family, market, liquidity\_source, token, side, rung | series key; `liquidity_source` is `clob` (the order book) |
| event\_time\_ns                           | a whole second; may not line up exactly with book update times       |
| fill\_status                              | `full`, `partial` (the book ran out), `empty` (nothing to trade against) or `error` |
| requested\_in                             | the rung's amount in dollars, on both buys and sells                 |
| filled\_in                                | what you put in: dollars on a buy, **contracts** on a sell; `"0"` when `empty` or `error` |
| out                                       | what you get: contracts on a buy, **dollars** on a sell; null when `empty` or `error` |
| avg\_price                                | average price per contract of `token`, 0 to 1; null when `empty` or `error` |
| error                                     | why `fill_status` is `error`, usually `gap_in_book` (the book is unknown); otherwise null |
| venue\_seq                                | Kalshi's book clock; may be null                                     |
| trigger                                   | always `grid`                                                        |

</details>

<details>

<summary>Depth Bars</summary>

`GET /v1/predict/depth/bars`, with the same filters as Depth, and optional `step` and `max_points`

Depth aggregated into time buckets, with the same series as Depth. `step` and `max_points` work as on [depth bars](spot-markets.md#depth). Buckets without depth rows are left out, and nothing is carried forward.

| Field                  | Note                                                                |
| ---------------------- | ------------------------------------------------------------------- |
| source, family, market, liquidity\_source, token, side, rung | series key                  |
| time                   | start of the bucket                                                 |
| step                   | bucket width, such as `5m`; useful with `step=auto`                 |
| samples                | depth rows in the bucket (not seconds)                              |
| filled                 | rows with a price, whether `full` or `partial`                      |
| requested\_in          | the rung's amount in dollars                                        |
| out, price             | output and average price of the last priced row                     |
| open\_price            | average price of the first priced row                               |
| min\_price, max\_price | across priced rows                                                  |

`out` and the prices are null when `filled` is 0. They can come from a `partial` fill, which covers less than `requested_in`, and bars don't say which rows were partial. Use Depth to check.

</details>

<details>

<summary>RFQs</summary>

`GET /v1/predict/rfqs`, filtered by `market` and `batch_id`

A **request for quote** (RFQ) is a trader asking others to price a given size. This endpoint logs RFQs being created and deleted, in rows ordered by time. It has no quotes or fills, and a deletion does not mean the RFQ traded. A `created` row may have no matching `deleted` row. There is no `family` parameter.

`market` matches the RFQ's own ticker, not a combo's legs. For a combo RFQ, get the legs from `/v1/predict/combos?combo_market=<market>`, with a window that includes the combo's creation.

| Field                    | Note                                                              |
| ------------------------ | ----------------------------------------------------------------- |
| source                   | `kalshi`                                                          |
| rfq\_id                  | Kalshi's RFQ ID, shared by the created and deleted rows           |
| batch\_id                | Kalshi's RFQ batch ID; null when the RFQ is not part of a batch   |
| market                   | RFQ's ticker; may be null                                         |
| collection\_id           | combo collection ticker; may be null                              |
| event\_time\_ns          |                                                                   |
| event\_kind              | `created` or `deleted`                                            |
| sizing\_mode             | `contracts` or `target_cost`                                      |
| requested\_size          | contracts; null unless `sizing_mode` is `contracts`               |
| target\_cost             | dollars; null unless `sizing_mode` is `target_cost`               |
| rest\_remainder          | as Kalshi sends it; may be null                                   |
| requester\_id            | Kalshi's creator ID as sent; may be null or empty                 |
| taker\_token, taker\_side | always null: an RFQ doesn't say which way the trader wants to go |

</details>

<details>

<summary>Combo Fills</summary>

`GET /v1/predict/combo-fills`, filtered by `market`, `requester_id` and `rfq_match`

One row per trade of a combo, with the combo's legs and, where one can be picked, the RFQ it likely came from. This endpoint answers in rows rather than series. Rows are ordered by `market` and then time, so they are not in time order across combos. There is no `family` parameter.

Combo fills are built after the trades they come from, so the most recent hours can have none yet, even when Trades already has them. `missing` does not show this.

Trades of one combo with the same `event_time_ns` are treated as one **execution**. An RFQ is a candidate for it if it has the same ticker and was deleted from 5 ms before to 50 ms after the trade. `rfq_match` says what was found:

* `unique`: one candidate. Its size is not checked.
* `by_size`: several candidates, and only one fits the execution's size.
* `ambiguous`: several candidates fit the size, so none is picked.
* `no_size_fit`: several candidates, none of which fits the size.
* `none`: no candidate.

New values may be added.

An RFQ sized in contracts or in dollars fits when it is close to the execution's size or notional. The fields from `rfq_id` to `rest_remainder` are filled only for `unique` and `by_size`, except that `requester_id` can also be set on `ambiguous` rows, when all the fitting RFQs share one. One RFQ can be matched to more than one execution, so don't add up `requested_size` or `target_cost` across rows.

| Field                     | Note                                                                  |
| ------------------------- | --------------------------------------------------------------------- |
| source                    | `kalshi`                                                              |
| market                    | the combo's ticker                                                    |
| trade\_id                 | Kalshi's trade ID                                                     |
| event\_time\_ns           | trade time                                                            |
| ingest\_seq, row          | ordering numbers, only useful to break ties                           |
| taker\_token              | `yes` or `no`, the contract the taker bought                          |
| taker\_side               | always `buy`                                                          |
| exec\_price               | price paid for `taker_token`                                          |
| size                      | contracts, may be fractional                                          |
| notional                  | dollars: `exec_price` × `size`                                          |
| execution\_size           | contracts in the whole execution, repeated on each of its rows, so don't add it up across rows |
| leg\_count                | number of legs; 0 when the legs aren't known                          |
| is\_same\_event\_parlay    | true when at least two legs belong to the same event; false when the legs aren't known |
| legs                      | one entry per leg: `market_id` (the leg's ticker), `event_id` (may be null), `side` (`yes` or `no`), and `token_id` and `push_payout_yes` (always null). Taken from the combo's recent RFQs, so empty when there are none: try `/v1/predict/combos?combo_market=<market>`, with a window that includes the combo's creation |
| rfq\_match                | see above                                                             |
| candidate\_rfqs           | number of candidate RFQs, before the size check                       |
| rfq\_id                   | Kalshi's RFQ ID; may be null                                          |
| requester\_id             | Kalshi's creator ID for the RFQ; may be null or empty. For a hidden requester it is the revealed ID or null, so it can differ from the RFQs endpoint                          |
| requester\_hidden         | true when the requester's ID was hidden and never revealed; null when no RFQ is picked |
| rfq\_created\_ns          | when the RFQ was created, Unix nanoseconds; may be null, for example when it was created hours before the trade               |
| time\_to\_fill\_ms         | milliseconds from RFQ creation to the trade; null when `rfq_created_ns` is |
| sizing\_mode              | `contracts` or `target_cost`; may be null                             |
| requested\_size           | contracts; null unless `sizing_mode` is `contracts`                   |
| target\_cost              | dollars; null unless `sizing_mode` is `target_cost`                   |
| rest\_remainder           | as Kalshi sends it; may be null                                       |
| tx\_ref, venue\_marks\_rfq, requester\_side | always null                                      |

</details>

## World

World markets trade onchain on Solana. World's markets and orders endpoints are keyed by `underlying` (e.g. `BTC-5m`); `/v1/coverage?resource=predict/markets` lists the underlyings that are available. Both require `underlying` and a [time window](README.md#conventions), and accept `limit` and `after`. Depth is different: it takes `source=world` instead of `underlying`.

The orders endpoint can be narrowed further with `market` (a market address from `/v1/predict/markets`) and `maker`, which can be repeated to select several makers.

<details>

<summary>Markets</summary>

`GET /v1/predict/markets`

The markets of an underlying that were open during the window, ordered by `open`. This endpoint answers in rows rather than series.

| Field                                  | Note                                                         |
| -------------------------------------- | ------------------------------------------------------------ |
| market                                 | market address                                               |
| underlying                             |                                                              |
| feed                                   | price feed ID, `0x`-prefixed hex                             |
| yes\_mint, no\_mint, cash\_mint        | outcome and cash token mints                                 |
| cash\_decimals, outcome\_decimals      |                                                              |
| open, close                            | Unix seconds                                                 |
| listing\_slot, listing\_tx\_index      | where the market was listed                                  |
| determined\_slot, determined\_tx\_index | where the outcome was determined; null until it is          |
| payout\_yes                            | cash paid per YES token; null until determined               |
| error                                  | why mints or decimals are null                               |

</details>

<details>

<summary>Orders</summary>

`GET /v1/predict/orders`, filtered by `market` and `maker`

Every order on the underlying, with which makers quoted and filled it. `maker` keeps the orders that maker filled. Rows are ordered by slot and `tx_index` in a single series.

| Field                            | Note                                                                                  |
| -------------------------------- | ------------------------------------------------------------------------------------- |
| time, slot, tx\_index, signature |                                                                                       |
| market                           | null when the order names no listed market                                            |
| taker                            | the swap's destination owner, else its fee payer                                      |
| token                            | `yes` or `no`                                                                         |
| side                             | `buy` spends cash, `sell` spends the outcome token                                    |
| swap\_mode                       | `ExactIn` or `ExactOut`                                                               |
| in\_amount                       | input before DFlow's fees                                                             |
| quote\_in\_amount                | input net of DFlow's fees                                                             |
| min\_out                         |                                                                                       |
| listed\_maker, candidate\_makers | the first maker the swap lists, and all of them                                       |
| filled\_maker, filled\_makers    | the maker that paid the most, and all makers that paid                                |
| actual\_in, actual\_out          | what the makers took and paid in total; filled orders only                            |
| price                            | cash per outcome token, from `actual_in` and `actual_out`                             |
| mint\_backed                     | whether a leg minted its outcome tokens                                               |
| outcome                          | `filled`, `reverted`, `unattributed` (no listed market or no maker paid), or `unsimulatable` |
| outcome\_reason, revert\_reason  |                                                                                       |
| quotes                           | each candidate maker's quote: `maker`, `maker_name`, `out_amount`, `price`, `error`   |

</details>

<details>

<summary>Depth</summary>

`GET /v1/predict/depth?source=world`, filtered by `market`, `liquidity_source`, `token`, `side` and `rung`, with a time window

Each maker's quote at each rung of its ladder. Amounts and prices, here and in World depth bars, are decimal strings (e.g. `"0.36"`). You must pass `source=world`, and it can't be combined with another source: a request without `source` leaves World out. `underlying` and `maker` are not accepted. To pick markets, take `market` addresses from `/v1/predict/markets`; to pick a maker, pass its address as `liquidity_source`.

One series per market, maker, token, side and rung.

| Field                                     | Note                                                                 |
| ----------------------------------------- | -------------------------------------------------------------------- |
| source, family, market, liquidity\_source, token, side, rung | series key; `source` is `world`, `family` is `standard`, `liquidity_source` is the maker's address |
| event\_time\_ns                           | time of the block, in Unix nanoseconds                               |
| venue\_seq                                | position onchain: slot × 1,048,576 + transaction index               |
| trigger                                   | `event`: quoted after the maker's accounts for the market changed    |
| fill\_status                              | `full`, `empty` (no output) or `error`                               |
| requested\_in                             | the rung's amount: cash on a buy, **outcome tokens** on a sell       |
| filled\_in                                | same as `requested_in` when `full`, otherwise `"0"`                  |
| out                                       | outcome tokens on a buy, cash on a sell; null unless `full`          |
| avg\_price                                | cash per outcome token; null unless `full`                           |
| error                                     | why the quote failed; null unless `fill_status` is `error`           |

`rung` goes from `0` to `12`, and rung `i` is 2^i (1 to 4,096): cash on a buy, outcome tokens on a sell. So World sell rungs can't be compared with Kalshi's, which are dollar amounts. Rungs `13` to `20` return nothing.

</details>

<details>

<summary>Depth Bars</summary>

`GET /v1/predict/depth/bars?source=world`, with the same filters as World depth, and optional `step` and `max_points`

World depth aggregated into time buckets, with the same series and the same bar fields as in Depth Bars under [Kalshi's Fields](#fields). The narrowest `step` is `1m`. `requested_in` is in outcome tokens on a sell, and there are no partial fills. Bars are built after the depth they come from, so a recent window can have none yet. `missing` is always empty here, so an empty result does not prove that nothing happened.

</details>

## Words used here

* **Order book:** the buy and sell orders waiting in a market. An order waiting there is **resting**.
* **Combo:** one market built from several others, called its **legs** (like a parlay).
* **RFQ (request for quote):** a trader asking others to name a price for a given size.
* **Family:** `standard` (ordinary markets), `combo` (tickers starting `KXMVE`) or `cover` (Kalshi's on-demand hedging contracts, such as on rainfall; tickers starting `KXRFQ`).
