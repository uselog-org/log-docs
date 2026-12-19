# Centralized Fee Collector *(Roadmap / V2)*

A core design principle of the LOG ecosystem is that **protocol value capture must never remain scattered across disconnected products**. Instead of letting DEX swap fees, launchpad fees, bridge tolls, and dApp template royalties sit fragmented in separate contracts, all modules route protocol revenue into one audited **Centralized Fee Collector**.

---

## 1. Revenue Sources Feeding the Collector

```
  LOG Swap AMM (20% of pool fees) ─────────┐
  LOG Studio Token Deployments ────────────┤
  Market Bonding-Curve Trade & Graduation ─┼──▶  Centralized Fee Collector Contract
  Ready-Made dApp Subscription / Fee ──────┤        (EVM Smart Contract Vault)
  ETH / BTC / IBC Bridge Routing Fees ─────┘
```

1. **LOG Swap Protocol Share:** Protocol fee cut (`20%` of gross AMM trading fees once activated via governance / setter).
2. **LOG Studio Launch & Factory Fees:** Fixed micro-fees paid in `LOG` when creators deploy tokens or spin up pre-built Studio dApps.
3. **Market Bonding-Curve Trading & Graduation Fees:** `1%` trading fee during bonding-curve price discovery plus a flat graduation conversion fee upon AMM LP seeding.
4. **Cross-Chain Bridge Toll:** Minimal protocol routing fee collected on Ethereum (`ETH/ERC-20`), Bitcoin (`wBTC/BTC`), and relayer-assisted bridge flows.

---

## 2. Automated 40 / 30 / 20 / 10 Distribution Split

Collected fees (in `WLOG`, `USDC`, or converted basket assets) are distributed transparently according to the **40 / 30 / 20 / 10** split:

| Allocation | Share | Mechanism & Purpose |
|---|---|---|
| **`xLOG` Stakers (Real Yield)** | **40%** | Distributed proportionally to long-term holders who escrow `LOG` into `xLOG`, rewarding committed governance participants with real protocol cashflow. |
| **`LOG` Buyback & Burn** | **30%** | Programmatically swaps collected protocol stablecoins/fees for `LOG` on LOG Swap and sends purchased `LOG` to a verifiable burn address, creating continuous deflationary demand. |
| **Validator & Staking Boost** | **20%** | Supplements PoS block rewards distributed to CometBFT validators and native `LOG` delegators, strengthening consensus security. |
| **Ecosystem Grant Treasury** | **10%** | Funds developer grants (via `join.uselog.xyz/developers`), security audits, liquidity bootstrapping incentives, and community builders. |

---

## 3. Why This Matters for Builders & Investors

- **Aligned Flywheel:** More Studio creators -> more Market volume -> more Swap trades & Bridge inflows -> higher `xLOG` yield + stronger `LOG` buyback-and-burn + larger validator & developer grant budgets.
- **No Extractive Mercenary Emissions:** Rewards come primarily from *real economic usage* across four product verticals rather than endless inflationary token printing.
- **Transparent On-Chain Accounting:** Every fee sweep and distribution epoch emits indexed events visible on `https://scan.uselog.xyz`.
