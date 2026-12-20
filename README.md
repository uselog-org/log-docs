---
description: >-
  Documentation for LOG Chain, a Cosmos EVM Layer 1 with IBC, an on-chain DEX, a
  launch studio and a central asset and price registry.
keywords:
  - LOG Chain
  - uselog
  - Cosmos EVM
  - documentation
icon: book
---

# LOG Chain Documentation

**LOG Chain** is a sovereign **Creator & dApp Launch Studio Chain** built on **Cosmos EVM (`logchain-1` / EVM Chain ID `76401`)**. It pairs native **Cosmos IBC interoperability** and instant CometBFT finality with **full Ethereum EVM smart-contract compatibility**, a centralized Asset Registry & USD Market Oracle, an on-chain AMM (**LOG Swap**), and an integrated **LOG Studio + Market** creation suite designed to let anyone launch tokens, bootstrap instant liquidity pools, deploy ready-made decentralized applications, and connect cross-chain liquidity without fragmenting ecosystems.

<a href="https://swap.uselog.xyz" class="button primary" data-icon="repeat">Open LOG Swap</a> <a href="https://join.uselog.xyz" class="button secondary" data-icon="rocket">Join the waitlist</a>

![LOG Chain ecosystem map: external chains connect into LOG Chain, which hosts LOG Studio, LOG Swap and the Central Asset Registry, all feeding the Centralized Fee Collector.](.gitbook/assets/log-ecosystem-map.svg)

## Start Here

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><i class="fa-wallet">:wallet:</i></td><td><strong>Set up your wallet</strong></td><td>Add LOG Chain to MetaMask and import tokens.</td><td><a href="guides/wallet-and-faucet-setup.md">wallet-and-faucet-setup.md</a></td></tr><tr><td><i class="fa-repeat">:repeat:</i></td><td><strong>Swap tokens</strong></td><td>Trade on LOG Swap and read Pro charts.</td><td><a href="guides/how-to-swap-and-pro-charts.md">how-to-swap-and-pro-charts.md</a></td></tr><tr><td><i class="fa-code">:code:</i></td><td><strong>Build on LOG Chain</strong></td><td>Connect with viem or Foundry and use the public APIs.</td><td><a href="guides/developer-api-and-contracts.md">developer-api-and-contracts.md</a></td></tr><tr><td><i class="fa-terminal">:terminal:</i></td><td><strong>Run a validator</strong></td><td>Hardware, ports and setup steps for node operators.</td><td><a href="guides/validator-node-guide.md">validator-node-guide.md</a></td></tr><tr><td><i class="fa-gem">:gem:</i></td><td><strong>Explore the tokenomics</strong></td><td>The five tokens, allocation and the fee flywheel.</td><td><a href="tokenomics/five-token-architecture.md">five-token-architecture.md</a></td></tr><tr><td><i class="fa-circle-check">:circle-check:</i></td><td><strong>Verify contracts</strong></td><td>Official contract addresses and price safety.</td><td><a href="security/verified-contracts-and-audits.md">verified-contracts-and-audits.md</a></td></tr></tbody></table>

## Official Ecosystem Portals

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><i class="fa-globe">:globe:</i></td><td><strong>Main Website</strong></td><td>Ecosystem overview &#x26; network telemetry<br><code>https://uselog.xyz</code></td><td><a href="https://uselog.xyz">https://uselog.xyz</a></td></tr><tr><td><i class="fa-repeat">:repeat:</i></td><td><strong>LOG Swap DEX</strong></td><td>Token swaps, Pro TradingView charts, Liquidity &#x26; Analytics<br><code>https://swap.uselog.xyz</code></td><td><a href="https://swap.uselog.xyz">https://swap.uselog.xyz</a></td></tr><tr><td><i class="fa-magnifying-glass">:magnifying-glass:</i></td><td><strong>Blockscout Explorer</strong></td><td>EVM blocks, verified contracts &#x26; token analytics<br><code>https://scan.uselog.xyz</code></td><td><a href="https://scan.uselog.xyz">https://scan.uselog.xyz</a></td></tr><tr><td><i class="fa-atom">:atom:</i></td><td><strong>Cosmos Explorer</strong></td><td>Validator set, PoS staking, governance &#x26; IBC<br><code>https://cosmos.explorer.uselog.xyz/logchain</code></td><td><a href="https://cosmos.explorer.uselog.xyz/logchain">https://cosmos.explorer.uselog.xyz/logchain</a></td></tr><tr><td><i class="fa-rocket">:rocket:</i></td><td><strong>Join / Builder Portal</strong></td><td>Email Waitlist, Developer Grants &#x26; Validator Applications<br><code>https://join.uselog.xyz</code></td><td><a href="https://join.uselog.xyz">https://join.uselog.xyz</a></td></tr><tr><td><i class="fa-plug">:plug:</i></td><td><strong>JSON-RPC / WebSocket</strong></td><td>EVM RPC for MetaMask, Foundry, Viem &#x26; Hardhat<br><code>https://rpc.uselog.xyz</code> / <code>wss://ws.uselog.xyz</code></td><td><a href="https://rpc.uselog.xyz">https://rpc.uselog.xyz</a></td></tr><tr><td><i class="fa-github">:github:</i></td><td><strong>GitHub Organization</strong></td><td>Open-source repositories &#x26; protocol specifications<br><code>https://github.com/uselog-org</code></td><td><a href="https://github.com/uselog-org">https://github.com/uselog-org</a></td></tr></tbody></table>

{% hint style="warning" %}
**Use official links only.** Other tokens may share the LOG ticker on other networks. Before you swap or send funds, confirm the network is LOG Chain (chain ID `76401`) and check contract addresses against [Verified Contracts & Price Safety](security/verified-contracts-and-audits.md).
{% endhint %}

## Documentation Status Indicators

Throughout these docs, components are clearly labeled by lifecycle status:

{% hint style="success" %}
**Live on Mainnet:** Production infrastructure deployed and operating on Chain ID `76401` (`logchain-1`).
{% endhint %}

{% hint style="info" %}
**In Active Development / Roadmap:** Smart contracts and modules being built for upcoming ecosystem releases (clearly noted so builders and partners always have an exact picture of live vs. planned functionality).
{% endhint %}
