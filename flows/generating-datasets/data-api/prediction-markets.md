# Prediction Markets

The Data API serves prediction market data for two venues, Kalshi and World. They are queried differently, so follow the section for your venue.

| Endpoint                     | Kalshi | World |
| ---------------------------- | ------ | ----- |
| `/v1/predict/markets`        | yes    | yes   |
| `/v1/predict/combos`         | yes    | no    |
| `/v1/predict/trades`         | yes    | no    |
| `/v1/predict/books`          | yes    | no    |
| `/v1/predict/rfqs`           | yes    | no    |
| `/v1/predict/orders`         | no     | yes   |
| `/v1/predict/depth`          | no     | yes   |
| `/v1/predict/depth/bars`     | no     | yes   |

## Kalshi

A Kalshi market is a yes-or-no question about an event. A YES contract pays $1 if the answer is yes. The **YES price** is the price of that contract in dollars, from 0 to 1. A market is named by its Kalshi ticker, passed as `market`.

### Words used here

* **Order book:** the buy and sell orders waiting in a market. An order waiting there is **resting**.
* **Combo:** one market built from several others, called its **legs** (like a parlay).
* **RFQ (request for quote):** a trader asking others to name a price for a given size.
* **Family:** `standard` (ordinary markets), `combo` (tickers starting `KXMVE`) or `cover` (Kalshi's on-demand hedging contracts, such as on rainfall; tickers starting `KXRFQ`).

### Getting started with Kalshi

1. **Get an API key.** Sign in at [dashboard.termina.technology](https://dashboard.termina.technology/login) and create a key. Keys created there have Data API access. Every request sends the key in the `X-API-Key` header (see [Access](README.md#access)).
2. **Install the libraries:** `pip install pandas requests`
3. **Run the example.** From [`example_query.py`](README.md#access), copy everything above the line starting `fills =`, set your key, and add the code below. It prints the first trades and book changes of one market.

```python
# A Bitcoin price market, over five minutes. Swap in your own ticker and window.
query = {
    "venue": "kalshi",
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

To find other tickers, use `/v1/predict/markets` (see Markets below). An active market can have thousands of book updates a minute, so start with a short window.

### Kalshi basics

* **Always pass `venue=kalshi`.**
* **Windows are times only:** `start` (inclusive) and `end` (exclusive), both required, in RFC 3339 whole seconds. Slot windows are refused.
* **`limit` and `after`** page results as described in [Conventions](README.md#conventions).
* **Prices, sizes and dollar amounts are decimal strings** (e.g. `"0.36"`). Convert them before doing math.
* **Timestamps differ by endpoint:** `event_time_ns` is Unix nanoseconds (trades, book updates, RFQs), `created_ms` is milliseconds (combos), and `open` / `close` are seconds (markets).
* **Sides are on the YES scale:** trades use `yes_side` (`buy` or `sell`), and book updates use `side` (`bid` or `ask`).
* **`missing` is always empty** on the combos, trades, books and RFQ endpoints. An empty result does not prove that nothing happened.
* If a query fails with status 400 or 504, add `print(resp.text)` before `resp.raise_for_status()` in `fetch` to see the error code. For `over_cap`, query fewer days and, on markets, trades and book updates, pass `family`. A window shorter than a day doesn't help, because the limit counts whole UTC days. For `timeout`, ask for a shorter window.

### What's available <a href="#whats-available" id="whats-available"></a>

`/v1/coverage?resource=predict/trades` (or `predict/books`, `predict/rfqs`, `predict/combos`) shows which dates have data.

* Keep the rows with `venue` equal to `kalshi` and read `first_date` and `last_date`. Ignore their other range fields.
* For trades and book updates there is one row per family, and the family is in the `market` field.
* A listed date can be only partly filled, and the two dates don't show gaps in between.
* Coverage does not list Kalshi markets for `predict/markets`, and its `market` filter does not accept a ticker.

<details>

<summary>Markets</summary>

`GET /v1/predict/markets`, filtered by `venue` and `family`

Standard and cover markets that were open during the window, ordered by `open` then `market`. This endpoint answers in rows rather than series. For combos, use Combos below.

Only markets that **opened** between the UTC day before `start` and the end of your window are searched. To find a long-running market, start your window no later than the day after it opened.

Don't pass `underlying`; it does not apply to Kalshi.

| Field                             | Note                                                                            |
| --------------------------------- | ------------------------------------------------------------------------------- |
| venue                             | `kalshi`                                                                        |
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
| venue                      | `kalshi`                                              |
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

Kalshi's trades, one series per venue, family and market. The **taker** is the trader whose order filled against one already resting in the book. On Kalshi the taker always buys either the YES or the NO contract. Buying NO is the same as selling YES, so use `yes_side` and `yes_price` to read everything on one YES scale.

| Field                  | Note                                                                |
| ---------------------- | ------------------------------------------------------------------- |
| venue, family, market  | series key                                                          |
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

**Changes** to each market's order book, one series per venue, family and market. It does not return book snapshots. Price levels that haven't changed since the last reset (or since `start`) are missing, so you can't rebuild the full book, and a best bid, best ask or depth computed from these rows may be wrong. Not every market with trades has book updates.

Both sides are priced on the YES scale: a `bid` is an order to buy YES, and an `ask` is an order to buy NO, already shown at its YES price. Don't convert it again.

Apply rows in the order returned. Right around a reset, the order can be slightly off. For a `level` row, set that side and price to `size`, and remove the level when `size` is `"0"`. On any other `event_kind`, discard the levels you hold.

| Field                 | Note                                                                    |
| --------------------- | ----------------------------------------------------------------------- |
| venue, family, market | series key                                                              |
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

<summary>RFQs</summary>

`GET /v1/predict/rfqs`, filtered by `market` and `batch_id`

A **request for quote** (RFQ) is a trader asking others to price a given size. This endpoint logs RFQs being created and deleted, in rows ordered by time. It has no quotes or fills, and a deletion does not mean the RFQ traded. A `created` row may have no matching `deleted` row. There is no `family` parameter.

`market` matches the RFQ's own ticker, not a combo's legs. For a combo RFQ, get the legs from `/v1/predict/combos?combo_market=<market>`, with a window that includes the combo's creation.

| Field                    | Note                                                              |
| ------------------------ | ----------------------------------------------------------------- |
| venue                    | `kalshi`                                                          |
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

## World

World markets trade onchain on Solana. World prediction market endpoints are keyed by `underlying` (e.g. `BTC-5m`) instead of `market`; `/v1/coverage?resource=predict/markets` lists the underlyings that are available. Each endpoint requires `underlying` and a [time window](README.md#conventions), and accepts `limit` and `after`.

The orders and depth endpoints can be narrowed further with `market` (a market address from `/v1/predict/markets`) and `maker`, which can be repeated to select several makers.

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

`GET /v1/predict/depth`, filtered by `market`, `maker`, `token`, `side` and `rung`

Each maker's quote at each rung of its ladder, one series per market, maker, token, side and rung.

| Field                                     | Note                                                         |
| ----------------------------------------- | ------------------------------------------------------------ |
| market, maker, maker\_name, token, side, rung | series key; `maker_name` falls back to the address       |
| time, slot                                |                                                              |
| tx\_index                                 | last transaction of the batch that triggered the quote       |
| trigger\_tx\_index                        | null when no transaction triggered it                        |
| in\_amount                                | cash on a buy, outcome tokens on a sell                      |
| out\_amount, price                        | null when the quote failed                                   |
| error                                     |                                                              |

</details>

<details>

<summary>Depth Bars</summary>

`GET /v1/predict/depth/bars`, filtered by `market`, `maker`, `token`, `side` and `rung`, with optional `step` and `max_points`

Maker depth aggregated into time buckets, one series per maker, token, side and rung. `step` and `max_points` work as on [depth bars](spot-markets.md#depth).

| Field                                  | Note                                                    |
| -------------------------------------- | ------------------------------------------------------- |
| maker, maker\_name, token, side, rung  | series key                                              |
| time                                   | start of the bucket                                     |
| samples, filled                        | slots measured, and slots that priced this rung         |
| in\_amount                             | the rung's ask at the last sample                       |
| market, out\_amount, price             | from the last valid quote                               |
| open\_price                            | from the first valid quote                              |
| min\_price, max\_price                 | across valid quotes                                     |

</details>
