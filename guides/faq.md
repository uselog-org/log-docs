---
keywords:
  - metamask
  - 0x vs log1
  - is it live
  - roadmap
  - faq
description: >-
  Quick answers about LOG Chain: tooling, addresses, pricing, what is live today
  and how to join.
icon: circle-question
---

# FAQ

**What is LOG Chain?**

LOG Chain is a Layer 1 blockchain that runs the Cosmos SDK and a full EVM (`logchain-1`, EVM chain ID `76401`). It supports Cosmos IBC and has a shared DEX and asset registry.

**Can I use MetaMask, Foundry and Hardhat?**

Yes. LOG Chain is EVM compatible (`chainId: 76401`, `coin_type: 60`), and `Multicall3` was deployed at genesis (`0xcA11bde05977b3631167028862bE2a173976CA11`). You can deploy Solidity contracts, verify source code on [scan.uselog.xyz](https://scan.uselog.xyz), and sign with MetaMask, Rabby or WalletConnect.

**Why do I have a `0x...` address and a `log1...` address?**

They are two encodings of the same public key hash (`ethsecp256k1`). Smart contracts, MetaMask and Blockscout use the `0x...` form. Cosmos modules (staking, governance, IBC relayers) use the `log1...` Bech32 form.

**How are USD prices calculated on LOG Swap and Blockscout?**

A single price engine (`swap.uselog.xyz/api/prices`) combines CoinGecko, Coinbase and DefiLlama with live AMM pools (`USDC/WLOG`, `MUZ/WLOG`). Prices are filtered by minimum pool size and labeled `high`, `medium`, `low` or `unavailable`. Thin pools that are easy to manipulate are never shown as authoritative USD prices.

**What is live today?**

* Live: LOG Chain (`logchain-1` / `76401`), CometBFT proof-of-stake, the Injective IBC `USDC` bridge (`channel-0`), LOG Swap (`swap.uselog.xyz`), the Blockscout and Ping.pub explorers, the Asset Registry and price engine, and the intake portals (`join.uselog.xyz`).
* Planned (V2 to V3): LOG Studio (token factory and app builder), LOG Market (bonding-curve launchpad), xLOG fee sharing, LP farming gauges, the Fee Collector, and the Ethereum and Bitcoin bridges.

Check [Network & Contracts](../overview/network-and-contracts.md) for verified contract addresses.

**Where can developers and validators apply?**

* Waitlist and updates: [join.uselog.xyz](https://join.uselog.xyz)
* Builders and Studio: [join.uselog.xyz/developers](https://join.uselog.xyz/developers)
* Validators: [join.uselog.xyz/validators](https://join.uselog.xyz/validators)
