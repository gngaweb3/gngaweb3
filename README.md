<div align="center">

# GNGA.WEB3 Protocol

[Whitepaper](https://gnga.tech/gngapaper) · [Website](https://gnga.tech) · [Roadmap](https://gnga.tech/roadmap) · [Verification Resources](https://gnga.tech/audit)

</div>

---

## Overview

GNGA.WEB3 Protocol is a decentralized, sovereign value ecosystem designed to capture, lock, and multiply tangible resources. $GNGA is its native token.

## The Vault

Multi-network reserve holding the protocol's backing assets (tokenized Gold, Layer 1/2 infrastructure; RWAs and tokenized equities planned for later phases). Outflows are restricted by code to two destinations: acquiring more backing assets, or buyback-and-burn of $GNGA.

Repository: [`gngaweb3/the-vault`](https://github.com/gngaweb3/the-vault) — on-chain monitoring and historical snapshot infrastructure for The Vault.

## The Four Engines

| Engine | Type | Function |
|---|---|---|
| 1 — Transactional Module | Internal | Captures trading fees (0.3% starting rate) from Protocol Owned Liquidity and other commercial modules as they deploy |
| 2 — Capital at Work | Internal | Up to 30% of backing assets placed in over-collateralized DeFi; 75% of yield buys backing assets, 25% buys back and burns $GNGA |
| 3 — Staking Lock-up | Internal | Locks circulating supply; reward issuance capped 1:1 against tokens already burned by Engine 2 |
| External — Emission Rounds | Macro | 9 milestone-triggered rounds (Formula 1.3); each round requires exponentially more capital into backing, issues proportionally fewer tokens |

These four mechanisms feed The Vault above and contract the circulating supply below.

## Economic Value Floor (EVF)

The protocol defines a mathematical floor for $GNGA's value, calculated from the value held in The Vault divided by the total token supply in circulation.

```
EVF = Total Value of the Real Tangible Support / Total Supply of Tokens in Circulation
```

Full specification: [Whitepaper](https://gnga.tech/gngapaper).

## $GNGA

- Three functions: backing indicator (EVF), utility unit (required for interaction with protocol modules), governance unit (voting on technical parameters within code-defined limits).
- Hard cap: 24,000,000 $GNGA. No inflationary mint function.
- No dividend or yield distribution to holders. Flows captured by the protocol are redirected to either acquiring more backing assets or buying back and burning $GNGA.

| | |
|---|---|
| **Network** | Polygon |
| **Contract** | `0x162c2352877C6afc4B483e76aD3238eEf011E1f9` |
| **Status** | Verified on [Polygonscan](https://polygonscan.com/token/0x162c2352877C6afc4B483e76aD3238eEf011E1f9) |

## Governance

Phase 1: Protected Governance. 3-of-3 multi-signature, restricted by a Scope Module (whitelist of authorized contracts) and a Delay Module (24-hour transparency window on changes). No token-voting DAO over treasury decisions. Planned transition to autonomous smart contracts and decentralized oracles in later phases. Full model: [Whitepaper, Sections 10–11](https://gnga.tech/gngapaper).

## Current status

Development phase, completed infrastructure, and pending milestones: [Live Roadmap](https://gnga.tech/roadmap).

## Repositories

| Repo | Contents |
|---|---|
| [`the-vault`](https://github.com/gngaweb3/the-vault) | On-chain transparency layer for The Vault: monitoring dashboard and hourly snapshot pipeline |
| [`audit`](https://github.com/gngaweb3/audit) | Sealed specifications for the protocol's audit and document certification system |

## Verification

| Resource | Verifies |
|---|---|
| [Audit Framework](https://gnga.tech/audit) | Sealed, on-chain history of protocol events (Hedera) |
| [Document Seals](https://gnga.tech/document-seals) | Cryptographic integrity of official documents |
| [Treasury Policy](https://gnga.tech/treasury-policy) | Rules governing Vault inflows/outflows |
| [Onchain Registry](https://gnga.tech/onchain-registry) | Index of Safe addresses and contracts referenced across repositories |
| [Hedera Topic `0.0.10603515`](https://hashscan.io/mainnet/topic/0.0.10603515) | Raw audit event ledger (HashScan) |

## Security

Vulnerability reports: **security.gnga@proton.me**. Do not open public issues for security disclosures.
