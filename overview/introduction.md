---
description: >-
  Why LOG Chain exists and its five ecosystem pillars, from the live core chain
  and DEX to the planned Studio and Fee Collector.
icon: lightbulb
---

# Introduction & Vision

## 1. What Problem LOG Chain Solves

Decentralized builders and creators today face an artificial split between two incompatible worlds:

1. **Fragmented Ethereum L2s:** Developers can deploy Solidity contracts easily, but face noisy sequencer competition, isolated asset silos without native cross-chain IBC routing, and zero turnkey launch infrastructure connecting newly created tokens to healthy DEX liquidity and explorer verification.
2. **Isolated Consumer & Launchpad Ecosystems:** High-velocity creator ecosystems (such as Move/Sui DeFi and Solana token markets) deliver seamless consumer UX, live charts, bonding-curve launches, and escrowed fee-sharing (`xCETUS`-style loyalty mechanics), yet require rewriting contracts in unfamiliar VMs and lack universal MetaMask/Foundry/Ethereum tooling.

**LOG Chain closes this gap by uniting both stacks on a single sovereign Layer 1:**

* **Universal EVM Tooling:** Deploy with Solidity, Foundry, Hardhat, MetaMask, WalletConnect/AppKit, Viem, and Wagmi using EVM Chain ID `76401`.
* **Native Cosmos IBC Interoperability:** Connect seamlessly to Cosmos ecosystems (including active IBC transfers such as USDC from Injective) via `ibc-go v10` and `x/erc20` automatic voucher mapping.
* **Sui-Inspired Consumer & DeFi UX:** Unified asset discovery, central real-time USD oracle feeds, TradingView Pro swap charts, and planned escrowed `xLOG` governance + fee sharing + concentrated/gamified Studio launch modules.

```mermaid
flowchart LR
    A["Ethereum tooling<br/>Solidity · MetaMask · Foundry · Viem"] --> L
    B["Cosmos IBC<br/>ibc-go v10 · x/erc20 voucher mapping"] --> L
    C["Sui-inspired UX<br/>central oracle · Pro charts · Studio launches"] --> L
    L(["LOG Chain<br/>one sovereign Layer 1"])
    classDef core fill:#1e3a8a,stroke:#5b8cff,color:#ffffff
    class L core
```

***

## 2. Core Ecosystem Pillars

### Pillar I — Core Chain & Cross-Chain Settlement _(Live)_

Cosmos SDK `v0.54.3` + CometBFT `v0.39.0` + Cosmos EVM runtime providing fast deterministic block finality, standard EIP-1559 fee market support, canonical `Multicall3`, and native IBC-to-ERC20 interoperability.

### Pillar II — Central Asset & Market Data Infrastructure _(Live)_

Unlike ecosystems where frontends maintain stale JSON files, LOG Chain operates a unified backend pipeline (`swap.uselog.xyz/api/*`):

* **Automatic Asset Discovery:** Detects newly deployed ERC-20, LP tokens, IBC vouchers, ERC-721, and ERC-1155 contracts automatically from chain blocks.
* **Persistent Media Store:** Validates, fingerprints (SHA-256), and serves stable content-addressed logos across the DEX, website, and explorers.
* **Central USD Price Engine:** Combines external stablecoin/market feeds with DEX pool derivations (`MUZ/WLOG -> WLOG/USDC -> USD`) and enforces liquidity thresholds and confidence scoring.

### Pillar III — LOG Swap DEX _(Live)_

A clean AMM trading and liquidity layer backed by verified `UniswapV2Factory`, `UniswapV2Router02`, and `WLOG` contracts, featuring Lite Swap, `Pro` TradingView candlestick charts, central oracle sparklines, Pool Distribution analytics, and wallet portfolio tracking.

### Pillar IV — LOG Studio & Market _(Planned / V2)_

A creator and builder factory combining:

1. **Token Factory:** One-click compliant ERC-20 creation with metadata submission directly to the Central Asset Registry.
2. **Market Bonding Curves:** Fair-launch price discovery markets that automatically graduate liquidity into permanent LOG Swap pools once funding targets are met.
3. **Ready-Made dApp Studio:** Modular smart-contract and UI templates (DEX modules, Staking Vaults, Farming pools, NFT collections) so builders ship complete decentralized products in minutes.

### Pillar V — Centralized Fee Collector & Flywheel _(Planned / V2)_

All ecosystem fees — DEX protocol swaps, Studio token creations, bonding-curve graduations, bridge fees, and dApp template deployments — route to a transparent **Centralized Fee Collector** splitting revenue across **`xLOG` real-yield stakers (`40%`)**, **`LOG` buyback & burn (`30%`)**, **validator & staking boosts (`20%`)**, and the **Ecosystem Grant Treasury (`10%`)**.

```mermaid
flowchart LR
    P1["I · Core chain<br/>& settlement"]:::live --> P2["II · Asset & market<br/>data"]:::live --> P3["III · LOG Swap<br/>DEX"]:::live --> P4["IV · LOG Studio<br/>& Market"]:::planned --> P5["V · Fee Collector<br/>& flywheel"]:::planned
    classDef live fill:#0f766e,stroke:#2dd4bf,color:#ffffff
    classDef planned fill:#92400e,stroke:#fbbf24,color:#ffffff
```

Green pillars are live on mainnet. Amber pillars are on the V2 roadmap.
