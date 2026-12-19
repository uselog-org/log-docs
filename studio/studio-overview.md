# LOG Studio & Market Overview *(Roadmap / V2)*

**LOG Studio & Market** transforms LOG Chain from a passive smart-contract ledger into a complete **creator and builder launch factory**. Modeled on the speed of modern consumer launchpads (like Solana token markets) and combined with Sui-grade DeFi UX and EVM composability, Studio + Market connects creation, price discovery, DEX liquidity, and application templates in a single pipeline.

---

## 1. Two Connected Surfaces

| Surface | Role | Target Users |
|---|---|---|
| **LOG Studio** | Creation & deployment workbench: Mint ERC-20 tokens, configure metadata + logos in the Central Registry, or deploy ready-made decentralized applications (Staking pools, Farms, Vaults, NFT drops). | Founders, Developers, Creators, Communities |
| **LOG Market** | Public discovery & fair-launch bonding-curve marketplace where anyone can discover newly launched coins, trade early along deterministic bonding curves, and track live progress toward automatic **LOG Swap graduation**. | Traders, Early Supporters, Liquidity Providers |

---

## 2. End-to-End Lifecycle: Idea -> Market -> Live DEX

```
┌───────────────────┐     ┌───────────────────────┐     ┌─────────────────────────┐
│  1. LOG Studio    │────▶│    2. LOG Market      │────▶│     3. LOG Swap DEX     │
│ Deploy Token +    │     │  Fair-Launch Bonding  │     │ Graduation Threshold    │
│ Upload Logo & URL │     │ Curve (Zero Rug-Pull) │     │ Hit -> Auto-Seed LP &   │
│  to Asset API     │     │                       │     │ Burn / Lock Initial LP  │
└───────────────────┘     └───────────────────────┘     └─────────────────────────┘
         │                                                           │
         └──────────────▶ Central Asset Registry & Blockscout ◀──────┘
                           (Instant Verified Metadata & Chart)
```

### Why Traditional Launches Fail vs. LOG Studio
- **Zero Hardcoded Icons or Broken Metadata:** When a creator deploys a token in LOG Studio, metadata (name, symbol, description, X/Telegram/Discord links, and verified logo artwork) registers straight into `swap.uselog.xyz/api/assets`, ensuring immediate display across LOG Swap charts and Blockscout.
- **Standardized Security:** Tokens deployed via the Studio Factory have immutable total supplies, zero hidden mint backdoors, and verifiable source code templates pre-matched on `scan.uselog.xyz`.
- **Two Launch Modes Supported:**
  1. **Bonding Curve Launch (`LOG Market`):** Fair-launch curve requiring zero upfront LP capital; graduates automatically into a permanent `LOG Swap` pool once target reserves accumulate.
  2. **Instant Fixed-LP Launch (`Direct to Pool`):** Founders with existing capital (`LOG` or `USDC`) can mint an ERC-20 and initialize a live `UniswapV2` pool inside a single guided transaction sequence.
