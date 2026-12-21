---
keywords:
  - chain id
  - '76401'
  - rpc url
  - contract addresses
  - endpoints
  - logchain-1
  - WLOG address
  - IBC channel
description: >-
  Chain IDs, public endpoints, verified contract addresses and IBC channels for
  LOG Chain mainnet (EVM chain ID 76401).
icon: network-wired
---

# Network & Contracts

Network settings and verified contracts for LOG Chain mainnet. Check the chain ID and contract addresses before you sign a transaction.

## Network

| Parameter               | Value                               |
| ----------------------- | ----------------------------------- |
| Chain name              | LOG Chain                           |
| Cosmos chain ID         | `logchain-1`                        |
| EVM chain ID            | `76401` (`0x12a71`)                 |
| Native token            | `LOG` (18 decimals)                 |
| Base denom              | `alog` (1 LOG = 10^18 alog)         |
| Bech32 prefixes         | `log` / `logvaloper` / `logvalcons` |
| Coin type (BIP-44)      | `60`                                |
| Genesis block timestamp | `2026-12-12T23:09:12.713386965Z`    |

## Public endpoints

| Service                   | Endpoint                                      |
| ------------------------- | --------------------------------------------- |
| EVM JSON-RPC              | `https://rpc.uselog.xyz`                      |
| EVM WebSocket             | `wss://ws.uselog.xyz`                         |
| Cosmos RPC (CometBFT)     | `https://cosmos-rpc.uselog.xyz`               |
| Cosmos REST               | `https://api.uselog.xyz`                      |
| Blockscout explorer       | `https://scan.uselog.xyz`                     |
| Cosmos explorer           | `https://cosmos.explorer.uselog.xyz/logchain` |
| LOG Swap and market API   | `https://swap.uselog.xyz/api`                 |
| Live price WebSocket      | `wss://swap.uselog.xyz/ws/prices`             |
| Token list (Uniswap spec) | `https://swap.uselog.xyz/api/token-list.json` |

## Contracts

All contracts below are source-verified on `https://scan.uselog.xyz`.

| Contract          | Role                                               | Address                                      | Block         |
| ----------------- | -------------------------------------------------- | -------------------------------------------- | ------------- |
| Multicall3        | Batch EVM reads                                    | `0xcA11bde05977b3631167028862bE2a173976CA11` | Genesis (`0`) |
| WLOG              | Wrapped LOG (18 decimals)                          | `0xDEA58ba8D4C6DDdf2795c75aCA45Cf97Df953584` | `52978`       |
| UniswapV2Factory  | DEX factory                                        | `0x9a5979ECB335e8CDdA610ED13814D34926F2Ffa7` | `52979`       |
| UniswapV2Router02 | Swap and liquidity router                          | `0x670C9835D44cF26365406cE0E3667984e9e4ed3F` | `52980`       |
| USDC              | IBC USD Coin (6 decimals), backed by Injective IBC | `0xdC283faA69626Bd371C18cCD0f60f1714b1790b8` | -             |
| MUZ               | Muz Coin (18 decimals)                             | `0x0a55f6B96458c9e53EE1f32b2170A75814b35bcC` | -             |
| MUZ / WLOG pair   | UNI-V2 LP token                                    | `0xFAbd7005CB1A913Ca960f9e5A14137191Da1A806` | `56577`       |
| USDC / WLOG pair  | UNI-V2 LP token                                    | `0xcb6aa912AEd3DDe3515f9A9b1d24F482d71b5D13` | `87626`       |

## IBC channel

| Counterparty              | Local channel | Counterparty channel | Asset                                                                                               |
| ------------------------- | ------------- | -------------------- | --------------------------------------------------------------------------------------------------- |
| Injective (`injective-1`) | `channel-0`   | `channel-515`        | `ibc/14769705A983F0CFD52C8574DC283FAA69626BD371C18CCD0F60F1714B1790B8`, mapped to the `USDC` ERC-20 |
