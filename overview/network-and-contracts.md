---
description: >-
  Chain IDs, public endpoints, verified contract addresses and IBC channels for
  LOG Chain mainnet (EVM chain ID 76401).
keywords:
  - chain id
  - '76401'
  - rpc url
  - contract addresses
  - endpoints
  - logchain-1
  - WLOG address
  - IBC channel
icon: network-wired
---

# Network Coordinates & Contracts

Canonical production parameters and verified smart-contract deployments for **LOG Chain Mainnet**. Always double-check Chain ID and contract addresses before signing transactions.

***

## 1. Network Identifiers

| Parameter                     | Value                                  |
| ----------------------------- | -------------------------------------- |
| **Chain Name**                | LOG Chain                              |
| **Cosmos Chain ID**           | `logchain-1`                           |
| **EVM Chain ID**              | `76401` (`0x12a71`)                    |
| **Native Token**              | `LOG` (`18` decimals)                  |
| **Native Cosmos Base Denom**  | `alog` (`1 LOG = 10^18 alog`)          |
| **Bech32 Account Prefix**     | `log` / `logvaloper` / `logvalcons`    |
| **Coin Type (BIP-44)**        | `60` (Ethereum `secp256k1` compatible) |
| **Genesis Block 1 Timestamp** | `2026-12-12T23:09:12.713386965Z`       |

***

## 2. Public Endpoints

| Service                       | Endpoint                                      |
| ----------------------------- | --------------------------------------------- |
| **EVM JSON-RPC (HTTP)**       | `https://rpc.uselog.xyz`                      |
| **EVM WebSocket**             | `wss://ws.uselog.xyz`                         |
| **Cosmos CometBFT RPC**       | `https://cosmos-rpc.uselog.xyz`               |
| **Cosmos REST (LCD)**         | `https://api.uselog.xyz`                      |
| **Blockscout EVM Explorer**   | `https://scan.uselog.xyz`                     |
| **Ping.pub Cosmos Explorer**  | `https://cosmos.explorer.uselog.xyz/logchain` |
| **LOG Swap DEX & Market API** | `https://swap.uselog.xyz/api`                 |
| **Live Price WebSocket**      | `wss://swap.uselog.xyz/ws/prices`             |
| **Token List (Uniswap Spec)** | `https://swap.uselog.xyz/api/token-list.json` |

***

## 3. Verified Core & Ecosystem Contracts (EVM `76401`)

All contracts below are source-verified on `https://scan.uselog.xyz`:

| Contract              | Symbol / Role       | EIP-55 Address                               | Block         | Notes                                                 |
| --------------------- | ------------------- | -------------------------------------------- | ------------- | ----------------------------------------------------- |
| **Multicall3**        | Canonical Multicall | `0xcA11bde05977b3631167028862bE2a173976CA11` | Genesis (`0`) | Standard batch EVM reads                              |
| **Wrapped LOG**       | `WLOG` (18 dec)     | `0xDEA58ba8D4C6DDdf2795c75aCA45Cf97Df953584` | `52978`       | 1:1 backed wrapped native `LOG`                       |
| **UniswapV2Factory**  | Core DEX Factory    | `0x9a5979ECB335e8CDdA610ED13814D34926F2Ffa7` | `52979`       | Permissionless constant-product pairs                 |
| **UniswapV2Router02** | Swap & LP Router    | `0x670C9835D44cF26365406cE0E3667984e9e4ed3F` | `52980`       | Multi-hop routing & native LOG unwrap                 |
| **IBC USD Coin**      | `USDC` (6 dec)      | `0xdC283faA69626Bd371C18cCD0f60f1714b1790b8` | —             | Backed by Injective IBC (`channel-0` ↔ `channel-515`) |
| **Muz Coin**          | `MUZ` (18 dec)      | `0x0a55f6B96458c9e53EE1f32b2170A75814b35bcC` | —             | Native LOG Chain ecosystem ERC-20                     |
| **MUZ / WLOG Pair**   | `UNI-V2` LP Token   | `0xFAbd7005CB1A913Ca960f9e5A14137191Da1A806` | `56577`       | Active AMM pool                                       |
| **USDC / WLOG Pair**  | `UNI-V2` LP Token   | `0xcb6aa912AEd3DDe3515f9A9b1d24F482d71b5D13` | `87626`       | USD stablecoin anchor pool                            |

#### How the core contracts connect

```mermaid
flowchart LR
    R["UniswapV2Router02<br/>swap & LP router"] -->|"routes through"| F["UniswapV2Factory"]
    R -->|"wraps / unwraps native LOG"| W["WLOG"]
    F -->|"creates"| P1["MUZ / WLOG pair"]
    F -->|"creates"| P2["USDC / WLOG pair"]
    P1 --- MUZ["MUZ"]
    P1 --- W
    P2 --- USDC["USDC (IBC)"]
    P2 --- W
    M["Multicall3<br/>batch EVM reads"]
```

***

## 4. IBC Channel Reference (Cosmos Layer)

| Counterparty                                    | Local Channel | Counterparty Channel | Asset / Denom Trace                                                                     |
| ----------------------------------------------- | ------------- | -------------------- | --------------------------------------------------------------------------------------- |
| **Injective** (`injective-1` / testnet interop) | `channel-0`   | `channel-515`        | `ibc/14769705A983F0CFD52C8574DC283FAA69626BD371C18CCD0F60F1714B1790B8` -> `USDC` ERC-20 |
