---
keywords:
  - run a node
  - validator setup
  - ports
  - sentry node
  - evmd
description: >-
  Hardware, ports, firewall rules and setup steps for running a LOG Chain node
  or validator.
icon: terminal
---

# Run a Validator

This guide covers hardware, settings, port rules and setup for a LOG Chain (`logchain-1` / EVM `76401`) full node or validator.

## Hardware

| Role               | CPU                   | Memory      | Storage (NVMe SSD)        | Network          |
| ------------------ | --------------------- | ----------- | ------------------------- | ---------------- |
| Validator node     | 4 to 8 vCPU (x86\_64) | 16 to 32 GB | 500 GB or more, high IOPS | 1 Gbps unmetered |
| Archive / RPC node | 8 or more vCPU        | 32 to 64 GB | 1 to 2 TB or more         | 1 Gbps unmetered |

* Operating system: Ubuntu 22.04 LTS or 24.04 LTS (64-bit).
* Build tools: Go `1.25+` with `CGO_ENABLED=1`, `gcc` and `make`.

## Configuration

| Parameter                       | Setting                                                                 |
| ------------------------------- | ----------------------------------------------------------------------- |
| Binary                          | `evmd` (Cosmos EVM)                                                     |
| Cosmos chain ID                 | `logchain-1`                                                            |
| EVM chain ID                    | `76401`                                                                 |
| Minimum gas prices (`app.toml`) | A non-zero floor in `alog`, in line with the network minimum fee policy |
| State sync / live RPC reference | `https://cosmos-rpc.uselog.xyz`                                         |
| REST reference                  | `https://api.uselog.xyz`                                                |

## Ports

Open only the peer port to the public, and keep administrative RPCs closed.

| Port            | Service                  | Policy for validators                                                        |
| --------------- | ------------------------ | ---------------------------------------------------------------------------- |
| `26656` (TCP)   | CometBFT P2P             | Public, through sentry nodes                                                 |
| `26657` (TCP)   | CometBFT RPC             | Private, localhost only on signing validators                                |
| `1317` (TCP)    | Cosmos REST              | Private, or behind a reverse proxy on RPC nodes                              |
| `8545` / `8546` | EVM JSON-RPC / WebSocket | Public RPC nodes only, behind a TLS reverse proxy. Off on signing validators |
| `9090` (TCP)    | gRPC                     | Private, internal indexer only                                               |

Do not expose port `26657`, port `8545` or your key files (`priv_validator_key.json`) on the public side of a validator that signs blocks. Put sentry nodes in front of it to absorb DDoS traffic.

## Set up

1. Build the binary. Clone the `uselog-org/log-chain` repository and run `make build` or `make install` with `CGO_ENABLED=1` to get `evmd`.
2.  Initialize the node home (`~/.evmd`):

    ```bash
    evmd init <moniker> --chain-id logchain-1
    ```
3. Download the genesis file from [cosmos-rpc.uselog.xyz/genesis](https://cosmos-rpc.uselog.xyz/genesis), set `persistent_peers` in `config.toml`, and optionally turn on CometBFT State Sync for a fast start.
4. Apply for onboarding and delegation support at [join.uselog.xyz/validators](https://join.uselog.xyz/validators). Send your moniker, operator details, infrastructure profile and contact information.
