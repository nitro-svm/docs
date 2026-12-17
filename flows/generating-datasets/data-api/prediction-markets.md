# Prediction Markets

Prediction market endpoints are keyed by `underlying` (e.g. `BTC-5m`) instead of `market`; `/v1/coverage?resource=predict/markets` lists the underlyings that are available. Each endpoint requires `underlying` and a [time window](README.md#conventions), and accepts `limit` and `after`.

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
