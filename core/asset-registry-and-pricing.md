---
description: >-
  How LOG Chain discovers assets automatically and prices them in USD, with
  confidence levels and live price streams.
keywords:
  - asset registry
  - USD price
  - price confidence
  - oracle
  - token logos
icon: database
---

# Central Asset Registry & USD Price Engine

One of the primary failure points in emerging blockchains is fragmented asset metadata: every DEX frontend, explorer, and portfolio app ends up hardcoding stale token lists, broken IPFS icons, and naive AMM spot prices that break when pools have shallow liquidity.

LOG Chain solves this at the infrastructure layer through a **Central Asset & Market Data Service** hosted at `https://swap.uselog.xyz/api/*` _(Live on Mainnet)_.

***

## 1. Architecture Overview

```mermaid
flowchart TB
    B["On-chain blocks & factory events<br/>ERC-20 · 721 · 1155 · IBC · LP"] --> D["Asset discovery<br/>on-chain scanner"]
    X["External oracle feeds<br/>CoinGecko · Coinbase · DefiLlama"] --> P["Price engine<br/>multi-source + depth confidence gate"]
    D --> P
    D --> R
    P --> R["Central Asset & Market Registry API<br/>media store · OHLCV history · WebSocket /ws/prices"]
    R --> S1["LOG Swap<br/>swap.uselog.xyz"]
    R --> S2["Blockscout<br/>scan.uselog.xyz"]
    R --> S3["External wallets<br/>Uniswap token list"]
```

***

## 2. Automatic Asset Discovery & Classification

Every block produced on LOG Chain is scanned continuously without requiring manual developer tickets for basic discovery:

| Asset Type          | Identifier Format                           | How Discovered                                                                                               |
| ------------------- | ------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| **Native Coin**     | `native:alog`                               | Genesis `LOG` (`18` decimals)                                                                                |
| **Wrapped Native**  | `eip155:76401/erc20:0xdea58b...`            | Verified `WLOG` contract                                                                                     |
| **IBC Vouchers**    | `eip155:76401/erc20:0xdc283f...`            | Cosmos `x/erc20` pair registration + IBC denom traces                                                        |
| **ERC-20 Tokens**   | `eip155:76401/erc20:<address>`              | Contract creation / `Transfer` logs + bytecode interface probe (`symbol`, `name`, `decimals`, `totalSupply`) |
| **LP Tokens**       | `eip155:76401/erc20:<pair>`                 | `PairCreated` events emitted by `UniswapV2Factory`                                                           |
| **NFT Collections** | `eip155:76401/erc721:<address>` / `erc1155` | `supportsInterface(0x80ac58cd / 0xd9b67a26)` & `Transfer` events                                             |

***

## 3. Content-Addressed Media Store

Approved token logos, collection banners, and creator-submitted icons are validated, hashed (`SHA-256`), normalized, and served through immutable content-addressed URLs:

```
GET https://swap.uselog.xyz/api/media/{sha256}?size=256
```

Supported sizes include `32`, `64`, `128`, `256`, and `original`. Invalid file types, oversized payloads, or SVG script payloads are rejected at ingest.

***

## 4. Layered USD Pricing & Manipulation Resistance

The **Price Engine** evaluates every asset every **20 seconds** across a strict trust hierarchy:

1. **External Authoritative Market Feeds:** Queries CoinGecko, Coinbase, and DefiLlama for benchmark assets (e.g., bridged `USDC`, major L1/BTC/ETH wrappers, and listed LOG markets once listed externally) using median aggregation and outlier rejection.
2. **Primary Stablecoin Anchor Pools:** Computes spot quotes from direct `<Asset>/USDC` AMM pools (`USDC/WLOG`) subject to minimum pool TVL gates.
3. **Derived Ecosystem Pair Pricing:** Values secondary ecosystem tokens via liquid intermediates: $$\text{Price}_{\text{MUZ/USD}} = \left(\frac{\text{Reserve}_{\text{WLOG}}}{\text{Reserve}_{\text{MUZ}}}\right) \times \text{Price}_{\text{WLOG/USD}}$$

```mermaid
flowchart TB
    S["Price request for an asset<br/>re-evaluated every 20 seconds"] --> L1{"External authoritative<br/>feeds available?"}
    L1 -->|"yes"| H1["Median of CoinGecko, Coinbase, DefiLlama<br/>confidence: high"]
    L1 -->|"no"| L2{"Direct USDC anchor pool<br/>TVL >= 5,000 USD?"}
    L2 -->|"yes"| H2["Spot price from the anchor pool<br/>confidence: high"]
    L2 -->|"no"| L3{"Derived via a liquid pair<br/>TVL >= 2,000 USD?"}
    L3 -->|"yes"| M1["Derived price<br/>confidence: medium"]
    L3 -->|"no"| L4{"Any pool-derived<br/>estimate?"}
    L4 -->|"yes"| LO["low_liquidity_below_threshold<br/>confidence: low"]
    L4 -->|"no"| U["No liquid anchor or external source<br/>confidence: unavailable"]
    classDef good fill:#0f766e,stroke:#2dd4bf,color:#ffffff
    classDef mid fill:#1e3a8a,stroke:#5b8cff,color:#ffffff
    classDef weak fill:#92400e,stroke:#fbbf24,color:#ffffff
    classDef none fill:#7f1d1d,stroke:#fb7185,color:#ffffff
    class H1,H2 good
    class M1 mid
    class LO weak
    class U none
```

### Honest Confidence Classifications

Every price record exposes `confidence`, `price_available`, and `status_reason`:

* **`high`:** Backed by external median sources or deep stablecoin anchor liquidity (`>= $5,000` TVL).
* **`medium`:** Derived from validated intermediate DEX pools above minimum depth (`>= $2,000` TVL).
* **`low`:** Pool-derived spot estimate below production depth thresholds (`status_reason: low_liquidity_below_threshold`).
* **`unavailable`:** No liquid anchor or external price source exists.

***

## 5. Real-Time Price Streams

Frontends, wallets, and Blockscout consume synchronized prices via:

* **REST Polling:** `GET /api/prices`, `GET /api/prices/LOG`, `GET /api/market/overview`
* **Historical Candles (OHLCV):** `GET /api/prices/history/{addressOrId}?interval=1m|1h|1d`
* **WebSocket:** `wss://swap.uselog.xyz/ws/prices`
* **Server-Sent Events (SSE):** `GET https://swap.uselog.xyz/api/stream/prices`
* **Blockscout Market Adapter:** `GET https://swap.uselog.xyz/api/v3/coins/list` & `simple/price`
