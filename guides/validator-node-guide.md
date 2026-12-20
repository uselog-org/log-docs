---
description: >-
  Hardware, ports, firewall rules and setup steps for running a LOG Chain node
  or validator.
keywords:
  - run a node
  - validator setup
  - ports
  - sentry node
  - evmd
icon: terminal
---

# Validator Node Guide

This guide outlines hardware specifications, configuration parameters, operational security, and onboarding steps for running a **LOG Chain (`logchain-1` / EVM `76401`)** full node or validator.

***

## 1. Recommended Hardware Specifications

| Role                   | CPU                | Memory (RAM) | Storage (NVMe SSD)     | Network          |
| ---------------------- | ------------------ | ------------ | ---------------------- | ---------------- |
| **Validator Node**     | 4–8 vCPU (x86\_64) | 16–32 GB     | 500 GB+ High-IOPS NVMe | 1 Gbps unmetered |
| **Archive / RPC Node** | 8+ vCPU            | 32–64 GB     | 1–2 TB+ NVMe           | 1 Gbps unmetered |

* **Operating System:** Ubuntu 22.04 LTS or 24.04 LTS (64-bit Linux).
* **Build Toolchain:** Go `1.25+` with `CGO_ENABLED=1`, `gcc`, `make`.

***

## 2. Canonical Chain Configuration

| Parameter                           | Setting                                                                     |
| ----------------------------------- | --------------------------------------------------------------------------- |
| **Chain Binary**                    | `evmd` (Cosmos EVM)                                                         |
| **Cosmos Chain ID**                 | `logchain-1`                                                                |
| **EVM Chain ID**                    | `76401`                                                                     |
| **Minimum Gas Prices (`app.toml`)** | Set non-zero fee floor in `alog` consistent with network minimum fee policy |
| **State Sync / Live RPC Reference** | `https://cosmos-rpc.uselog.xyz`                                             |
| **REST Reference**                  | `https://api.uselog.xyz`                                                    |

***

## 3. Port Matrix & Firewall Hardening

Operators running validators should expose only required peer ports publicly while locking down administrative RPCs:

| Port            | Service           | Validator Policy                                                                    |
| --------------- | ----------------- | ----------------------------------------------------------------------------------- |
| `26656` (TCP)   | CometBFT P2P      | **Public / Sentry Peer Mesh**                                                       |
| `26657` (TCP)   | CometBFT RPC      | **Private / Localhost only** on signing validators                                  |
| `1317` (TCP)    | Cosmos REST API   | Private / Reverse Proxy on RPC nodes only                                           |
| `8545` / `8546` | EVM JSON-RPC / WS | Public RPC nodes behind TLS reverse proxy only; disabled on pure signing validators |
| `9090` (TCP)    | gRPC              | Private / Internal indexer use only                                                 |

```mermaid
flowchart LR
    P["Peers on the internet"] <-->|"26656 P2P"| S["Sentry nodes<br/>public peer mesh"]
    S <-->|"private network"| V["Signing validator<br/>26657 localhost only<br/>EVM RPC disabled"]
    U["Users & dApps"] -->|"TLS"| PR["Reverse proxy"] --> RN["Public RPC nodes<br/>8545 / 8546 EVM · 1317 REST"]
    IDX["Internal indexer"] -->|"9090 gRPC, private"| RN
    classDef core fill:#1e3a8a,stroke:#5b8cff,color:#ffffff
    classDef warn fill:#7f1d1d,stroke:#fb7185,color:#ffffff
    class V warn
    class S,RN core
```

{% hint style="danger" %}
Never expose port `26657`, `8545`, or node key material (`priv_validator_key.json`) on public interfaces of an active consensus-signing validator. Use a Sentry Node architecture for DDoS isolation.
{% endhint %}

***

## 4. Building & Joining the Network

{% stepper %}
{% step %}
### Build the Binary

Clone the public `uselog-org/log-chain` repository and run `make build` or `make install` with `CGO_ENABLED=1` to produce `evmd`.
{% endstep %}

{% step %}
### Initialize Node Home (`~/.evmd`)

```bash
evmd init <moniker> --chain-id logchain-1
```
{% endstep %}

{% step %}
### Fetch Genesis & Configure Peers

Download the canonical `genesis.json` from [cosmos-rpc.uselog.xyz/genesis](https://cosmos-rpc.uselog.xyz/genesis), configure `persistent_peers` in `config.toml`, and optionally enable CometBFT State Sync for rapid catch-up.
{% endstep %}

{% step %}
### Apply for Validator Onboarding & Delegation Support

Submit your node moniker, operator details, infrastructure profile, and contact information through the official onboarding intake:

<a href="https://join.uselog.xyz/validators" class="button primary" data-icon="server">Apply to become a validator</a>
{% endstep %}
{% endstepper %}
