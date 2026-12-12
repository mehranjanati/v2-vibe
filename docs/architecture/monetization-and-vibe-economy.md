# Monetization and Vibe Economy (CANONICAL)

> **Status:** introduced with Master Architecture alignment **D23** (PROPOSED,
> 2026-12-12). "Vibe Economy" is the name for the platform's **native** economic
> model — independent of blockchain by construction. It preserves D6 (charge
> where durable value accrues — runs, outcomes, take-rate; never seats or raw
> tokens), O6 (pricing only after evidence), and D14 (no token/chain in MVP).
> Naming is open for Architecture Review (O37).

## 1. Principle

The Vibe Economy accounts value **without** a blockchain. Blockchain is an
optional settlement domain layered on later
([`blockchain-and-web3.md`](blockchain-and-web3.md)); the native economy must
work, and be specified, with no chain, no token, and no custody.

## 2. Economic participants

| Participant | Receives |
|---|---|
| Users | outcomes from Intelligence they run or buy |
| Creators | authoring revenue for Intelligence they publish |
| Intelligence Publishers | distribution revenue (free/paid/subscription/usage) |
| Runtime Providers | metered execution revenue |
| Tool and Capability Providers | revenue for capabilities an Intelligence resolves to |
| Platform | take-rate and margin, for runs and evaluated outcomes |

## 3. Economic models

Free · Open Source · Paid Intelligence · Subscription · Usage-based ·
Pay-per-Outcome · Runtime Revenue · Revenue Sharing · Enterprise Contracts.
Any combination may apply per artifact; the model is declared on the manifest
level (license + commercial offer), never assumed from the artifact type.

## 4. Attribution and revenue distribution

Attribution follows the **dependency closure**, not a flat label. When an
Outcome is verified, revenue is distributed across the Intelligence version's
full closure — the System, its component Agents/Teams, the Skills they invoke,
and the Tools/capabilities they resolve — according to declared, auditable
terms. The closure itself is the source of truth
([`composition-lock.md`](composition-lock.md)), so attribution survives
composition and redistribution. Creator attribution is preserved even when an
Intelligence is composed into another and republished.

## 5. License and provenance constraints

Economic accounting must respect, never override, license and provenance: an
Open Source artifact cannot be silently resold under incompatible terms, and
redistribution cannot strip a contributor's attribution. These constraints are
the same provenance rules that govern composition
([`intelligence-domain-model.md`](intelligence-domain-model.md)).

## 6. Evidence-based accounting

Only **verified usage and Outcome evidence** counts
([`outcome-and-performance-model.md`](outcome-and-performance-model.md)), never
best-effort logs. Metering reads durable run/step results
(`backend/pkg/metering`), preserving the execution contract's metering rule
(D16 C18).

## 7. No native token

There is **no native Vibe token** (D14). The economy is specified fiat-first;
stablecoin escrow and on-chain settlement are the optional Web3 track
([`../ecosystem/11-web3-network-economy.md`](../ecosystem/11-web3-network-economy.md),
W3.2), gated to M5 and never a prerequisite.