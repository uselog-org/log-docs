---
keywords:
  - asset registry
  - USD price
  - price confidence
  - oracle
  - token logos
description: >-
  How LOG Chain discovers assets automatically and prices them in USD, with
  confidence levels and live price streams.
icon: database
---

# Asset Registry & Prices

LOG Chain runs one service for asset data and prices at `https://swap.uselog.xyz/api/*`. It is live on mainnet. Wallets, explorers and apps can read token lists, logos and USD prices from it instead of keeping their own lists.

## Asset discovery

The service scans every block and lists the assets it finds.

| Asset type      | Identifier                                   | How it is found                                                                                       |
| --------------- | -------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| Native coin     | `native:alog`                                | Genesis `LOG` (18 decimals)                                                                           |
| Wrapped native  | `eip155:76401/erc20:0xdea58b...`             | The verified `WLOG` contract                                                                          |
| IBC tokens      | `eip155:76401/erc20:0xdc283f...`             | `x/erc20` pair registration and IBC denom traces                                                      |
| ERC-20 tokens   | `eip155:76401/erc20:<address>`               | Contract creation and `Transfer` logs, then a check of `symbol`, `name`, `decimals` and `totalSupply` |
| LP tokens       | `eip155:76401/erc20:<pair>`                  | `PairCreated` events from `UniswapV2Factory`                                                          |
| NFT collections | `eip155:76401/erc721:<address>` or `erc1155` | `supportsInterface` (`0x80ac58cd` / `0xd9b67a26`) and `Transfer` events                               |

## Logos

Approved token logos and collection images are checked, hashed with SHA-256, resized, and served from a fixed address:

```
GET https://swap.uselog.xyz/api/media/{sha256}?size=256
```

Sizes are `32`, `64`, `128`, `256` and `original`. Invalid file types, oversized files and SVG files with scripts are rejected.

## USD prices

The price engine updates every asset every 20 seconds. It uses three sources in this order:

**(1) External feeds**

CoinGecko, Coinbase and DefiLlama, using the median and dropping outliers. This covers benchmark assets such as bridged `USDC`.

**(2) Stablecoin anchor pools**

A spot price from a direct `<Asset>/USDC` pool (for example `USDC/WLOG`), if the pool is large enough.

**(3) Derived prices**

Other tokens are priced through a liquid pair:

$$\text{Price}_{\text{MUZ/USD}} = \left(\frac{\text{Reserve}_{\text{WLOG}}}{\text{Reserve}_{\text{MUZ}}}\right) \times \text{Price}_{\text{WLOG/USD}}$$

## Confidence levels

Every price has `confidence`, `price_available` and `status_reason` fields.

* `high`: backed by external median sources, or by a stablecoin anchor pool with at least `$5,000` TVL.
* `medium`: derived through validated pools with at least `$2,000` TVL.
* `low`: a pool estimate below those depth levels (`status_reason: low_liquidity_below_threshold`).
* `unavailable`: no liquid anchor and no external price.

## Price streams

* REST: `GET /api/prices`, `GET /api/prices/LOG`, `GET /api/market/overview`
* Candles (OHLCV): `GET /api/prices/history/{addressOrId}?interval=1m|1h|1d`
* WebSocket: `wss://swap.uselog.xyz/ws/prices`
* Server-sent events: `GET https://swap.uselog.xyz/api/stream/prices`
* Blockscout adapter: `GET https://swap.uselog.xyz/api/v3/coins/list` and `simple/price`
