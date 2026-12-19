# Central Asset Registry & USD Price Engine

One of the primary failure points in emerging blockchains is fragmented asset metadata: every DEX frontend, explorer, and portfolio app ends up hardcoding stale token lists, broken IPFS icons, and naive AMM spot prices that break when pools have shallow liquidity.

LOG Chain solves this at the infrastructure layer through a **Central Asset & Market Data Service** hosted at `https://swap.uselog.xyz/api/*` *(Live on Mainnet)*.

---

## 1. Architecture Overview

```
   On-Chain Blocks & Factory Events           External Oracle Feeds
      (ERC-20, 721, 1155, IBC, LP)         (CoinGecko, Coinbase, DefiLlama)
                 │                                       │
                 ▼                                       ▼
      ┌────────────────────┐                 ┌────────────────────────┐
      │  Asset Discovery   │────────────────▶│      Price Engine      │
      │  On-Chain Scanner  │                 │ Multi-Source + Depth   │
      └─────────┬──────────┘                 │     Confidence Gate    │
                │                            └───────────┬────────────┘
                ▼                                        │
      ┌──────────────────────────────────────────────────▼────────────┐
      │               Central Asset & Market Registry API             │
      │   Metadata Media Store · OHLCV History · WebSocket /ws/prices │
      └─────────┬──────────────────┬──────────────────┬───────────────┘
                │                  │                  │
                ▼                  ▼                  ▼
            LOG Swap          Blockscout         External Wallets
         (swap.uselog.xyz)  (scan.uselog.xyz)   (Uniswap TokenList)
```

---

## 2. Automatic Asset Discovery & Classification

Every block produced on LOG Chain is scanned continuously without requiring manual developer tickets for basic discovery:

| Asset Type | Identifier Format | How Discovered |
|---|---|---|
| **Native Coin** | `native:alog` | Genesis `LOG` (`18` decimals) |
| **Wrapped Native** | `eip155:76401/erc20:0xdea58b...` | Verified `WLOG` contract |
| **IBC Vouchers** | `eip155:76401/erc20:0xdc283f...` | Cosmos `x/erc20` pair registration + IBC denom traces |
| **ERC-20 Tokens** | `eip155:76401/erc20:<address>` | Contract creation / `Transfer` logs + bytecode interface probe (`symbol`, `name`, `decimals`, `totalSupply`) |
| **LP Tokens** | `eip155:76401/erc20:<pair>` | `PairCreated` events emitted by `UniswapV2Factory` |
| **NFT Collections** | `eip155:76401/erc721:<address>` / `erc1155` | `supportsInterface(0x80ac58cd / 0xd9b67a26)` & `Transfer` events |

---

## 3. Content-Addressed Media Store

Approved token logos, collection banners, and creator-submitted icons are validated, hashed (`SHA-256`), normalized, and served through immutable content-addressed URLs:

```text
GET https://swap.uselog.xyz/api/media/{sha256}?size=256
```

Supported sizes include `32`, `64`, `128`, `256`, and `original`. Invalid file types, oversized payloads, or SVG script payloads are rejected at ingest.

---

## 4. Layered USD Pricing & Manipulation Resistance

The **Price Engine** evaluates every asset every **20 seconds** across a strict trust hierarchy:

1. **External Authoritative Market Feeds:** Queries CoinGecko, Coinbase, and DefiLlama for benchmark assets (e.g., bridged `USDC`, major L1/BTC/ETH wrappers, and listed LOG markets once listed externally) using median aggregation and outlier rejection.
2. **Primary Stablecoin Anchor Pools:** Computes spot quotes from direct `<Asset>/USDC` AMM pools (`USDC/WLOG`) subject to minimum pool TVL gates.
3. **Derived Ecosystem Pair Pricing:** Values secondary ecosystem tokens via liquid intermediates:
   $$\text{Price}_{\text{MUZ/USD}} = \left(\frac{\text{Reserve}_{\text{WLOG}}}{\text{Reserve}_{\text{MUZ}}}\right) \times \text{Price}_{\text{WLOG/USD}}$$

### Honest Confidence Classifications

Every price record exposes `confidence`, `price_available`, and `status_reason`:
- **`high`:** Backed by external median sources or deep stablecoin anchor liquidity (`>= $5,000` TVL).
- **`medium`:** Derived from validated intermediate DEX pools above minimum depth (`>= $2,000` TVL).
- **`low`:** Pool-derived spot estimate below production depth thresholds (`status_reason: low_liquidity_below_threshold`).
- **`unavailable`:** No liquid anchor or external price source exists.

---

## 5. Real-Time Price Streams

Frontends, wallets, and Blockscout consume synchronized prices via:
- **REST Polling:** `GET /api/prices`, `GET /api/prices/LOG`, `GET /api/market/overview`
- **Historical Candles (OHLCV):** `GET /api/prices/history/{addressOrId}?interval=1m|1h|1d`
- **WebSocket:** `wss://swap.uselog.xyz/ws/prices`
- **Server-Sent Events (SSE):** `GET https://swap.uselog.xyz/api/stream/prices`
- **Blockscout Market Adapter:** `GET https://swap.uselog.xyz/api/v3/coins/list` & `simple/price`
