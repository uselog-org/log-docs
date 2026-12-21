---
keywords:
  - viem
  - foundry
  - api
  - websocket
  - token list
  - verify contract
description: >-
  Connect to LOG Chain with viem or Foundry, and use the public asset and market
  data APIs.
icon: code
---

# Developer Quickstart

LOG Chain supports standard Ethereum JSON-RPC and WebSockets, Cosmos RPC and REST, and public asset and market data APIs, so apps, wallets and bots do not need hardcoded contract lists or their own price code.

## Connect with viem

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

## Deploy and verify with Foundry

```bash
forge create src/MyToken.sol:MyToken \
  --rpc-url https://rpc.uselog.xyz \
  --private-key $PRIVATE_KEY

forge verify-contract <DEPLOYED_ADDRESS> src/MyToken.sol:MyToken \
  --chain-id 76401 \
  --verifier blockscout \
  --verifier-url https://scan.uselog.xyz/api
```

## Public APIs

Base URL: `https://swap.uselog.xyz/api`

| Endpoint                                                      | Description                                                                                                |
| ------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `GET /api/assets`                                             | All discovered tokens, wrapped assets, IBC assets, LP tokens and NFTs (`?type=`, `?search=`, `?verified=`) |
| `GET /api/assets/native`                                      | Metadata and valuation for native `LOG`                                                                    |
| `GET /api/assets/{address}`                                   | Metadata, verification state, markets and latest USD price for one asset                                   |
| `GET /api/assets/token-list.json` (or `/api/token-list.json`) | Uniswap token list for chain ID `76401`                                                                    |
| `GET /api/media/{sha256}?size=256`                            | Token or collection logo (`32`, `64`, `128`, `256`, `original`)                                            |
| `GET /api/prices`                                             | Latest USD prices, sources, 24h change and confidence                                                      |
| `GET /api/prices/LOG`                                         | USD price and status of native `LOG`                                                                       |
| `GET /api/prices/history/{addressOrId}?interval=1h`           | OHLCV candles (`1m`, `15m`, `1h`, `4h`, `1d`)                                                              |
| `GET /api/market/overview`                                    | DEX TVL, 24h volume, active pools and tracked asset counts                                                 |
| `GET /api/market/capabilities`                                | Active pricing adapters, confidence gates and oracle coverage                                              |
| `GET /api/v3/coins/list` and `/simple/price`                  | CoinGecko-compatible adapter used by Blockscout                                                            |
| `GET /api/stream/prices`                                      | Server-sent events with live prices                                                                        |
| `WSS wss://swap.uselog.xyz/ws/prices`                         | WebSocket stream of live ticks and market changes                                                          |

Example:

```bash
curl -s https://swap.uselog.xyz/api/prices | jq .
curl -s https://swap.uselog.xyz/api/token-list.json | jq .
```

## Token metadata

Creators who deploy an ERC-20, ERC-721 or ERC-1155 contract on LOG Chain can submit a logo, description, website and social links, so every app shows the project's branding without code changes.

* Builder portal: [join.uselog.xyz/developers](https://join.uselog.xyz/developers)
