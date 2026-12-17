# Prebuilt Datasets

Similar to bundles, a few prebuilt datasets are available off-the-shelf. They make it possible to analyze execution quality and liquidity across venues without building a replay pipeline, even for teams new to Solana's programming model.

More specifically, these datasets can answer questions like: where a venue's quotes diverge from what aggregators see, how deep each pool actually is at a given size, and which swaps a venue lost and at what price.

| Dataset                       | Description                                                                                   | Endpoint                                                                 |
| ----------------------------- | --------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| Onchain Depths                | Liquidity depth for each venue, computed directly from onchain pool state.                    | [`/v1/depth`, `/v1/depth/bars`](data-api/spot-markets.md#depth)          |
| Aggregator Fidelity           | How Jupiter Metis' quotes for the same venues compare against their onchain depth.            | [`/v1/fidelity`, `/v1/fidelity/summary`](data-api/spot-markets.md#aggregator-fidelity) |
| Executed + Hypothetical Fills | Fills that were executed, alongside fills each venue would have received had it won the swap. | [`/v1/estimated-fills`, `/v1/estimated-fills/hops`](data-api/spot-markets.md#execution) |

All datasets are queried through the [Data API](data-api/README.md), which also lists the fields of each endpoint.
