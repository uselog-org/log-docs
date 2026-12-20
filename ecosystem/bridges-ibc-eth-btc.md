---
description: >-
  How assets reach LOG Chain: the live Injective IBC bridge and the planned
  Ethereum (V2) and Bitcoin (V3) bridges.
keywords:
  - IBC
  - Injective
  - USDC bridge
  - Ethereum bridge
  - Bitcoin
icon: bridge
---

# Cross-Chain Bridges (IBC, Ethereum & Bitcoin)

LOG Chain is designed from day one as an interoperable liquidity hub bridging **Cosmos IBC ecosystems**, **Ethereum / EVM networks**, and **Bitcoin** into one unified settlement environment.

```mermaid
flowchart LR
    COS["Cosmos IBC chains<br/>Injective today"]:::live -->|"Live"| L
    ETH["Ethereum / EVM networks<br/>canonical bridge"]:::planned -->|"Planned · V2"| L
    BTC["Bitcoin<br/>wrapped / threshold-secured BTC"]:::planned -->|"Planned · V3"| L
    L(["LOG Chain<br/>logchain-1 · EVM 76401"]):::core --> FC["Centralized Fee Collector<br/>bridge routing fees"]:::planned
    classDef live fill:#0f766e,stroke:#2dd4bf,color:#ffffff
    classDef planned fill:#92400e,stroke:#fbbf24,color:#ffffff
    classDef core fill:#1e3a8a,stroke:#5b8cff,color:#ffffff
```

***

## 1. Cosmos IBC Bridge (Live on Mainnet)

{% hint style="success" %}
**Live on Mainnet.** The Injective IBC channel is active today.
{% endhint %}

Because LOG Chain natively integrates Cosmos SDK (`x/ibc`, `ibc-go`) with `x/erc20` conversion middleware, assets transferred over Inter-Blockchain Communication (IBC) work seamlessly across both Cosmos modules and EVM smart contracts (MetaMask, LOG Swap, Blockscout).

### Active IBC Channels

| Counterparty Chain            | LOG Chain Channel | Counterparty Channel | Bridged Token       | EVM ERC-20 Contract                          |
| ----------------------------- | ----------------- | -------------------- | ------------------- | -------------------------------------------- |
| **Injective (`injective-1`)** | `channel-0`       | `channel-515`        | `USDC` (6 decimals) | `0xdC283faA69626Bd371C18cCD0f60f1714b1790b8` |

### How IBC-to-ERC-20 Auto-Conversion Works

1. A relayer delivers an ICS-20 `MsgRecvPacket` from a connected Cosmos chain (such as Injective) to `logchain-1`.
2. LOG Chain verifies light-client state proofs and mints the canonical IBC voucher (`ibc/<HASH>`).
3. The `x/erc20` module maps registered IBC vouchers directly to canonical EVM ERC-20 contracts so users can immediately trade them on [LOG Swap](https://swap.uselog.xyz) using standard EVM wallets without manual wrapping steps.

```mermaid
sequenceDiagram
    participant X as Counterparty chain (e.g. Injective)
    participant Rel as Relayer
    participant L as logchain-1
    participant E as x/erc20
    participant U as MetaMask / LOG Swap
    X->>Rel: ICS-20 transfer packet
    Rel->>L: MsgRecvPacket
    L->>L: Verify light-client proofs, mint ibc voucher
    L->>E: Registered voucher
    E-->>U: Canonical ERC-20 (e.g. USDC), tradable immediately
```

{% hint style="info" %}
Registered IBC ERC-20 assets such as `USDC` (`0xdC283faA69626Bd371C18cCD0f60f1714b1790b8`) are automatically classified by the LOG Asset Registry with `asset_type = 'ibc'` and indexed alongside native ERC-20s.
{% endhint %}

***

## 2. Ethereum & EVM Canonical Bridge (Planned — V2)

{% hint style="warning" %}
**Planned for V2.** This bridge is not live on mainnet yet.
{% endhint %}

To attract native Ethereum liquidity (`ETH`, `USDC`, `USDT`, `WBTC`) without fragmenting token standards, LOG Chain V2 introduces a dedicated EVM canonical bridge architecture:

* **Lock-and-Mint / Burn-and-Release Vaults:** Canonical Ethereum assets locked on Ethereum L1 (or supported L2s) mint verified, non-spoofable representations on LOG Chain (`chainId: 76401`).
* **Attestation & Light-Client Security:** Cross-chain state commitments backed by multi-party validator attestations, challenge windows, and rate-limited withdrawal circuit breakers.
* **Unified Gas Abstraction (Paymaster Support):** First-time bridgers arriving from Ethereum with `USDC` or `ETH` can automatically receive sponsored gas or atomic swap-for-`LOG` during bridge claim so they never get stranded with zero `LOG` for gas.
* **Protocol Revenue Capture:** Modest cross-chain bridge fees route directly into the **Centralized Fee Collector**, fueling `xLOG` real yield and `LOG` buyback-and-burn.

***

## 3. Bitcoin Liquidity Integration (Planned — V3)

{% hint style="warning" %}
**Planned for V3.** This bridge is not live on mainnet yet.
{% endhint %}

LOG Chain V3 expands bridge support to native Bitcoin liquidity:

* **Wrapped / Threshold-Secured BTC (`LBTC` / `WBTC`):** Allow Bitcoin holders to bring BTC liquidity into LOG Swap pools, LOG Studio collateral pairs, and lending markets.
* **IBC + Cosmos Ecosystem Routing:** Leverage interoperability adapters (such as Babylon/Nomic-style custody models or institutional threshold custody) to keep bridged BTC verifiable, auditable, and strictly backed 1:1 on-chain.

***

## Security Principles for Cross-Chain Assets

| Control                         | Design Standard                                                                                                                                         |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **No Multi-Issuer Collisions**  | Each canonical bridged asset has a single authoritative registry mapping per origin chain/channel (`ibc_denom` or bridge vault ID).                     |
| **Per-Epoch Rate Limits**       | Planned EVM/BTC bridges enforce sliding-window outflow caps per 24 hours to contain worst-case exploit blast radius.                                    |
| **Asset Registry Verification** | Bridged tokens receive explicit metadata tags (`Verified`, origin chain, channel ID, decimals) surfaced across `scan.uselog.xyz` and `swap.uselog.xyz`. |
