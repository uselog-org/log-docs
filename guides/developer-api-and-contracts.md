---
description: >-
  Connect to LOG Chain with viem or Foundry, and use the public asset and market
  data APIs.
keywords:
  - viem
  - foundry
  - api
  - websocket
  - token list
  - verify contract
icon: code
---

# Developer Quickstart & Public APIs

LOG Chain provides 100% standard Ethereum JSON-RPC, WebSockets, Cosmos RPC/REST, and unified **Central Asset & Market Data APIs** so dApps, wallets, and bots can integrate without hardcoding contract lists or custom price math.

```mermaid
flowchart LR
    APP["dApps · wallets · bots"] --> EVM["EVM JSON-RPC & WebSocket<br/>rpc.uselog.xyz · ws.uselog.xyz"]
    APP --> COS["Cosmos RPC & REST<br/>cosmos-rpc.uselog.xyz · api.uselog.xyz"]
    APP --> API["Asset & market data API<br/>swap.uselog.xyz/api · /ws/prices · SSE"]
    APP --> EXP["Blockscout explorer & verification<br/>scan.uselog.xyz"]
    EVM --> CH["LOG Chain<br/>EVM 76401 · logchain-1"]
    COS --> CH
    API -->|"indexes blocks"| CH
    EXP -->|"indexes blocks"| CH
    classDef core fill:#1e3a8a,stroke:#5b8cff,color:#ffffff
    class CH core
```

***

## 1. EVM Quickstart (`viem` / `ethers.js` / Foundry)

{% tabs %}
{% tab title="viem chain definition" %}
```ts
import { defineChain } from 'viem';

export const logChain = defineChain({
  id: 76401,
  name: 'LOG Chain',
  nativeCurrency: { name: 'LOG', symbol: 'LOG', decimals: 18 },
  rpcUrls: {
    default: {
      http: ['https://rpc.uselog.xyz'],
      webSocket: ['wss://ws.uselog.xyz'],
    },
  },
  blockExplorers: {
    default: { name: 'LOG Chain Explorer', url: 'https://scan.uselog.xyz' },
  },
  contracts: {
    multicall3: {
      address: '0xcA11bde05977b3631167028862bE2a173976CA11',
      blockCreated: 0,
    },
  },
});
```
{% endtab %}

{% tab title="Deploy & verify with Foundry" %}
```bash
forge create src/MyToken.sol:MyToken \
  --rpc-url https://rpc.uselog.xyz \
  --private-key $PRIVATE_KEY

forge verify-contract <DEPLOYED_ADDRESS> src/MyToken.sol:MyToken \
  --chain-id 76401 \
  --verifier blockscout \
  --verifier-url https://scan.uselog.xyz/api
```
{% endtab %}
{% endtabs %}

***

## 2. Public Asset & Market Data APIs

Base URL: **`https://swap.uselog.xyz/api`**

| Endpoint                                                        | Description                                                                                                                        |
| --------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `GET /api/assets`                                               | Paginated directory of all discovered tokens, wrapped assets, IBC assets, LP tokens, and NFTs (`?type=`, `?search=`, `?verified=`) |
| `GET /api/assets/native`                                        | Canonical metadata and valuation record for native `LOG`                                                                           |
| `GET /api/assets/{address}`                                     | Full asset metadata, verification state, markets, and latest USD price                                                             |
| `GET /api/assets/token-list.json` _(or `/api/token-list.json`)_ | Uniswap Token List JSON (`ChainId 76401`) for external wallets and DEXs                                                            |
| `GET /api/media/{sha256}?size=256`                              | Content-addressed immutable token/collection logo (`32`, `64`, `128`, `256`, `original`)                                           |
| `GET /api/prices`                                               | Latest USD valuations, price sources, 24h change, and confidence levels                                                            |
| `GET /api/prices/LOG`                                           | Dedicated native `LOG` USD valuation & status                                                                                      |
| `GET /api/prices/history/{addressOrId}?interval=1h`             | OHLCV historical candles (`1m`, `15m`, `1h`, `4h`, `1d`)                                                                           |
| `GET /api/market/overview`                                      | Chain-wide DEX TVL, 24h volume, active pools, and tracked asset counts                                                             |
| `GET /api/market/capabilities`                                  | Active pricing adapters, confidence gates, and live oracle coverage                                                                |
| `GET /api/v3/coins/list` & `/simple/price`                      | CoinGecko-compatible adapter consumed by Blockscout and tooling                                                                    |
| `GET /api/stream/prices`                                        | Server-Sent Events (SSE) real-time price updates                                                                                   |
| `WSS wss://swap.uselog.xyz/ws/prices`                           | Real-time WebSocket stream for live ticks and market deltas                                                                        |

### Example Request: Fetch Native & Token Prices

```bash
curl -s https://swap.uselog.xyz/api/prices | jq .
curl -s https://swap.uselog.xyz/api/token-list.json | jq .
```

***

## 3. Public Metadata Submission API (Token Creators)

Creators who deploy an ERC-20, ERC-721, or ERC-1155 contract on LOG Chain can submit logos, descriptions, website URLs, and social links so all ecosystem apps automatically reflect verified project branding without code changes or frontend redeploys.

* **Creator Intake & Builder Portal:** [https://join.uselog.xyz/developers](https://join.uselog.xyz/developers)

<a href="https://join.uselog.xyz/developers" class="button primary" data-icon="rocket">Open the Builder Portal</a>
