---
description: >-
  How the Studio token factory, bonding-curve pricing and automatic graduation
  into LOG Swap are designed to work.
icon: industry
---

# Token Factory & Bonding Curve Graduation

{% hint style="warning" %}
**Status: Planned (V2 roadmap).** The Studio token factory and LOG Market bonding curves are not live on mainnet yet. Design details may change before launch; see the [Legal Disclaimer](../legal-disclaimer.md).
{% endhint %}

This document specifies the smart-contract mechanics powering **LOG Studio's Token Factory** and **LOG Market's Bonding Curve** system.

***

## 1. Studio ERC-20 Factory Mechanics

Creators deploy compliant, deterministic ERC-20 tokens via `StudioTokenFactory.sol` without writing Solidity:

### Configurable Parameters

* **Token Name & Symbol** (e.g., `Alpha Coin`, `ALPHA`)
* **Decimals:** Fixed standard `18` decimals for consistent AMM & wallet math
* **Total Supply:** Minted 100% at deployment (`1,000,000,000` default for Market bonding curves, or custom fixed cap for Direct-LP launches)
* **Creator Metadata Payload:** Uploaded directly to LOG's Content-Addressed Media Store (`swap.uselog.xyz/api/assets/{address}/metadata`) with optional creator EIP-191 ownership signature

### Built-In Anti-Rug Protections

* **Ownership Renounced by Default:** Market-curve tokens revoke `mint` and `pause` privileges at creation so supply can never be inflated after launch.
* **Deterministic Bytecode:** Every deployed token uses the verified factory blueprint, allowing automatic contract source verification on Blockscout (`scan.uselog.xyz`).

***

## 2. Bonding Curve Price Discovery (`LOG Market`)

Before a token reaches deep AMM liquidity, LOG Market provides a deterministic **virtual constant-product bonding curve**:

$$(X_{\text{virtual}} + x) \cdot (Y_{\text{virtual}} - y) = k_{\text{curve}}$$

Where:

* $x$ = cumulative `LOG` (or `USDC`) deposited into the market contract
* $y$ = cumulative launch tokens purchased by participants
* Every buy increases marginal price smoothly along the curve; every sell returns `LOG` from real curve reserves without slippage surprises from external liquidity gaps.

### Curve Parameters & Fee Split

* **Market Trading Fee (`1.0%`):** Collected during bonding-curve buys and sells and forwarded directly to the **Centralized Fee Collector**.
* **Anti-Snipe Guard:** Optional per-wallet max buy cap during the initial launch blocks.

***

## 3. Automatic Graduation into LOG Swap

Once cumulative real reserves inside a bonding curve reach the **Graduation Threshold** (target benchmark: equivalent to deep AMM bootstrap liquidity in `LOG` / `WLOG` + remaining token inventory):

1. **Bonding Curve Locks:** Market swaps pause cleanly in the exact graduating transaction.
2. **Pool Initialization:** The Market contract wraps `LOG -> WLOG` and calls `UniswapV2Router02.addLiquidity(...)` on LOG Swap.
3. **Permanent LP Locking / Burn:** Minted `UNI-V2` LP tokens are transferred to the dead/burn address (`0x000...dEaD`), guaranteeing permanent, non-withdrawable base liquidity.
4. **Immediate Live Trading:** `log-swap-dex-indexer` detects `PairCreated` within seconds, surfacing the token on `swap.uselog.xyz`, `Pro` TradingView charts, and `Central Market Oracle` feeds.

```mermaid
stateDiagram-v2
    [*] --> Deployed: StudioTokenFactory mints 100% of supply
    Deployed --> Trading: Bonding curve opens
    Trading --> Trading: Buys and sells with 1.0% fee to the Fee Collector
    Trading --> Graduating: Real reserves reach the graduation threshold
    Graduating --> Locked: Curve locks and market swaps pause
    Locked --> PoolSeeded: Wrap LOG to WLOG then addLiquidity on Router02
    PoolSeeded --> LPBurned: UNI-V2 LP tokens sent to the burn address
    LPBurned --> LiveDEX: Indexer sees PairCreated and the token goes live on LOG Swap
    LiveDEX --> [*]
```
