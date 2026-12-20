---
description: >-
  Informational-only notice: no financial advice, roadmap features are
  forward-looking, software is non-custodial, and prices carry confidence
  labels.
icon: scale-balanced
---

# Legal Disclaimer

The information published in the LOG Chain documentation (`log-docs`), including protocol specifications, smart contract interfaces, tokenomics models, roadmap modules, fee distributions, and financial mechanisms, is provided strictly for **informational and educational purposes only**.

## 1. No Financial, Investment, or Legal Advice

Nothing in this documentation constitutes financial advice, investment advice, trading recommendations, an offer or solicitation to buy or sell any digital asset, or a promise of future economic return. Digital assets and decentralized finance (DeFi) protocols involve substantial market, smart-contract, liquidity, and regulatory risk. Users should evaluate all parameters independently and consult qualified legal or tax professionals in their jurisdiction before interacting with on-chain contracts.

## 2. Forward-Looking Statements & Roadmap Features

Sections marked **Planned** or **Roadmap** (such as LOG Studio contracts, Market bonding-curve graduation, liquidity farming emissions, `xLOG` escrowed fee sharing, and third-party Bitcoin/Ethereum bridge adapters) represent architectural designs and development objectives. Protocol parameters, launch schedules, emission splits, and contract architectures remain subject to security audits, governance review, and technical iteration prior to mainnet deployment.

```mermaid
flowchart LR
    A["Planned / Roadmap feature"] --> G
    subgraph G["Subject to"]
        direction TB
        B["Security audits"]
        C["Governance review"]
        D["Technical iteration"]
    end
    G --> E["Mainnet deployment"]
```

## 3. Non-Custodial Software

LOG Chain validators, RPC operators, DEX smart contracts (`UniswapV2Factory`, `UniswapV2Router02`, `WLOG`), and open-source frontends operate on a non-custodial basis. Users retain sole control and responsibility over their private keys, seed phrases, wallet approvals, and transaction signatures. Compromised keys or irreversible on-chain transactions cannot be reversed by contributors or operators.

## 4. Oracle & Market Data Honesty Policy

USD prices displayed across LOG Swap (`swap.uselog.xyz`), Blockscout (`scan.uselog.xyz`), and public APIs combine external market sources with on-chain DEX observations and carry explicit **confidence classifications** (`high`, `medium`, `low`, `unavailable`). Low-liquidity pool ratios are clearly flagged and never constitute an appraisal or guarantee of redeemable fiat value.
