# Spot Markets

### What data is available

| Data                                      | What it shows                                                  | Endpoint                                 |
| ----------------------------------------- | -------------------------------------------------------------- | ---------------------------------------- |
| [Depth](#depth)                           | each venue's quote at each USD size, and in time buckets       | `/v1/depth`, `/v1/depth/bars`            |
| [Execution](#execution)                   | what each venue would have filled, and swap counts             | `/v1/estimated-fills`, `/v1/estimated-fills/hops`, `/v1/swaps/counts` |
| [Aggregator Fidelity](#aggregator-fidelity) | how Jupiter Metis' quotes compare with onchain depth         | `/v1/fidelity`, `/v1/fidelity/summary`   |

`/v1/coverage` shows which slot ranges and dates each endpoint holds (see [Coverage](README.md#discovery)).

### How to query

Every endpoint below requires `market` and a [window](./#conventions); it optionally accepts `scope`, `limit`, and `after`. Endpoints marked with `venue` accept it repeated (`venue=HumidiFi&venue=SolFi`) to limit the answer to those venues; without it, every venue is included.

### Depth

<details>

<summary>Depth</summary>

`GET /v1/depth`, filtered by `venue`, `side`, `size_usd`, and `trigger`, with optional `by`

The onchain depth probes behind the Onchain Depths dataset: each venue's quote at each rung of the USD ladder.

* `by=pool` (default) returns every pool's quote at each probe, including `trigger` (`grid` for once per slot, `event` for after a transaction touched the market).
* `by=venue` returns the venue's best quote per slot, with `tx_index`, `trigger`, `route` and `price_impact_bps` left null.

| Field                  | Note                                                           |
| ---------------------- | -------------------------------------------------------------- |
| venue, side, size\_usd | series key                                                     |
| time, slot             |                                                                |
| tx\_index              | transaction an `event` probe followed                          |
| trigger                | `grid` or `event`                                              |
| pool                   |                                                                |
| route                  | how the probe was framed                                       |
| in\_amount             | what the rung asked to spend                                   |
| spent\_amount          | what the probe actually spent, null when it didn't fill        |
| out\_amount            | output, null when it didn't fill                               |
| partial                | whether the probe spent less than it asked                     |
| price                  | quote tokens per base token                                    |
| price\_impact\_bps     | rate compared against the lowest filled rung of the same probe |

</details>

<details>

<summary>Depth Bars</summary>

`GET /v1/depth/bars`, filtered by `venue`, `side` and `size_usd`, with optional `step` and `max_points`

Venue depth aggregated into time buckets, one series per venue, side and size. `step` accepts `1s`, `5s`, `10s`, `15s`, `30s` and the widths listed under swap counts; `auto` works the same way.

| Field                                                   | Note                                                     |
| ------------------------------------------------------- | -------------------------------------------------------- |
| venue, side, size\_usd                                  | series key                                               |
| time                                                    | start of the bucket                                      |
| samples                                                 | slots with a row for this venue, side and size           |
| filled                                                  | slots with a valid quote                                 |
| partial                                                 | of those, slots where the quote spent less than it asked |
| in\_amount                                              | the rung's ask at the last sample                        |
| pool, spent\_amount, out\_amount, price, close\_partial | from the last valid quote in the bucket                  |
| open\_spent\_amount, open\_out\_amount, open\_price     | from the first valid quote in the bucket                 |
| min\_price, max\_price                                  | across valid quotes in the bucket                        |

Quote fields are null when `filled` is 0.

</details>

### Execution

<details>

<summary>Estimated Fills</summary>

`GET /v1/estimated-fills`, filtered by `venue`

What each venue would have filled on every historical swap of the market, alongside what the swap actually filled onchain. Each series is one template of one venue; rows are ordered by slot, `tx_index`, `ix_index`, `leg_index`.

| Field                            | Note                                                                 |
| -------------------------------- | -------------------------------------------------------------------- |
| venue, template                  | series key; a template is one way of routing to the venue            |
| time, slot                       |                                                                      |
| tx\_index, ix\_index, leg\_index | position of the swap in its block, transaction and instruction       |
| signature                        | of the original transaction                                          |
| input\_token, output\_token      | symbols as `/v1/markets` names them                                  |
| swap\_mode                       | `ExactIn` or `ExactOut`                                              |
| amount                           | the fixed side: input for `ExactIn`, output for `ExactOut`           |
| estimated\_fill                  | the venue's fill on the other side                                   |
| l1\_fill                         | what the original swap filled, in the same token as `estimated_fill` |
| outcome                          | e.g. `filled`, `reverted`                                            |

</details>

<details>

<summary>Estimated Hops</summary>

`GET /v1/estimated-fills/hops`, with optional `min_usd`

The largest hops of the market in the window, each split into the venues that filled it onchain and what every probed venue would have filled instead. `min_usd` keeps hops above that size and is one of `0` (default), `100`, `1000`, `10000` or `100000`.

The answer is the `limit` largest hops, returned in chain order as a single page, so `after` and `venue` aren't accepted.

| Field                                 | Note                                                                      |
| ------------------------------------- | ------------------------------------------------------------------------- |
| time                                  | Unix milliseconds                                                         |
| slot, tx\_index, ix\_index            |                                                                           |
| call\_ordinal, hop\_index, leg\_index | position within a route; `hop_index` is null for a swap outside a route   |
| signature                             |                                                                           |
| aggregator                            | null for a direct swap                                                    |
| side, swap\_mode                      |                                                                           |
| base\_amount, usd                     | hop size in the base and quote token                                      |
| shares                                | list of the venues that filled the hop onchain, largest first (see below) |

Each share has a `venue` (a `/v1/venues` label or `other`), `program`, `base_amount`, `usd`, `replay` (the share as the replayed original took it), and `estimates`: one per probed venue, with its `outcome`, `lag_blocks` (blocks between the state it was priced on and the hop) and `fill` (`base_amount` and `usd`).

</details>

<details>

<summary>Swap Counts</summary>

`GET /v1/swaps/counts`, filtered by `venue`, with optional `min_usd`, `unit`, `by`, `step` and `max_points`

Swap counts and volume per time bucket. `unit=leg` (default) counts individual venue fills; `unit=hop` counts hops of the whole market. With legs, `by=venue` (default) returns one series per venue and `by=market` one series summed over venues. `min_usd` works as on hops.

`step` sets the bucket width (`1m`, `2m`, `5m`, `10m`, `15m`, `30m`, `1h`, `2h`, `1d`). It defaults to `auto`, which picks the finest width that gives at most `max_points` buckets (default 1,000).

| Field | Note                                      |
| ----- | ----------------------------------------- |
| venue | series key; null for a market-wide series |
| time  | start of the bucket                       |
| count | legs or hops above `min_usd`              |
| usd   | their summed quote token amount           |

</details>

### Aggregator Fidelity

Fidelity measures the gap between Jupiter Metis' quote for a venue and the venue's onchain ladder one slot earlier. A time window includes every UTC date it touches in full, and `size_usd` snaps to the market's `router_sizes_usd`.

<details>

<summary>Fidelity</summary>

`GET /v1/fidelity`, filtered by `venue`, `side` and `size_usd`

A histogram of the gap per date, one series per date, venue, side and size.

| Field                        | Note                                                                                               |
| ---------------------------- | -------------------------------------------------------------------------------------------------- |
| date, venue, side, size\_usd | series key                                                                                         |
| bin                          | 0 holds gaps under 0.001 bps; bins grow on a log scale of ratio 1.0025, negative for negative gaps |
| value\_bps                   | the bin's center, `sign(bin) × 0.001 × 1.0025^(abs(bin) − 1)`                                      |
| count                        | router quotes in the bin                                                                           |

</details>

<details>

<summary>Fidelity Summary</summary>

`GET /v1/fidelity/summary`, filtered by `venue`, `side` and `size_usd`, with optional `group`

The median gap per venue, side and size. `group=window` (default) merges the whole window into one row each, and `group=date` returns one row per date.

| Field             | Note                                                                  |
| ----------------- | --------------------------------------------------------------------- |
| date, venue, side | series key; `date` is null with `group=window`                        |
| size\_usd         |                                                                       |
| count             | router quotes                                                         |
| median\_bps       | median gap                                                            |
| median\_base      | median base amount the router was asked to sell; null on the buy side |

</details>
