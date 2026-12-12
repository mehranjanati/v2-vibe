# Blockchain and Web3 Architecture (CANONICAL BOUNDARY)

> **Status:** `LONG_TERM_STRATEGIC_TRACK_NOT_MVP`. This file is the master
> index of the optional future Web3 track; every domain below is DNA
> **PROPOSED** or **DESIGNED**, never implemented, except the Smart Contract IR
> separation (D22, schema + gate only). No code, runtime, migration, dependency
> or deployment is implied.

## 1. Principle

Blockchain is an **optional** execution, ownership, identity and economic
domain reachable by Intelligence through explicit capabilities. It must never
become a mandatory dependency of Vibe Core. The native economy
([`monetization-and-vibe-economy.md`](monetization-and-vibe-economy.md)) and
the execution plane ([`../ecosystem/06-runtime-and-execution-architecture.md`](../ecosystem/06-runtime-and-execution-architecture.md))
are blockchain-independent by construction.

## 2. Domains and index

| Domain | Scope | Canonical docs |
|---|---|---|
| Blockchain Control Plane | chain connectivity, transaction lifecycle, deployment records, monitoring — a capability domain, not a new plane that owns identity | [`web3-chain-abstraction.md`](web3-chain-abstraction.md), [`web3-infra-readiness.md`](web3-infra-readiness.md) |
| Chain Abstraction | EVM-first, provider/chai abstractions, provider-agnostic | [`web3-chain-abstraction.md`](web3-chain-abstraction.md), [`adr-web3-chain-abstraction.md`](adr-web3-chain-abstraction.md), [`adr-web3-evm-first.md`](adr-web3-evm-first.md) |
| Smart Contract Intelligence | specification, generation, compilation, testing, simulation; security gates before deploy | [`web3-smart-contract-ir.md`](web3-smart-contract-ir.md), [`web3-solidity-generation-scope.md`](web3-solidity-generation-scope.md), [`web3-compilation-and-artifacts.md`](web3-compilation-and-artifacts.md), [`web3-security-gates.md`](web3-security-gates.md) |
| Wallet and Authority | wallet-first signing, no agent private keys, no autonomous high-risk mainnet signing | [`web3-security-signing.md`](web3-security-signing.md), [`web3-signing-and-deployment.md`](web3-signing-and-deployment.md) |
| Interoperability / LayerZero | optional modular adapter — never LayerZero types in System IR | [`web3-layerzero-interop.md`](web3-layerzero-interop.md), [`adr-web3-layerzero-adapter.md`](adr-web3-layerzero-adapter.md) |
| Tokenization / On-chain Economy | optional settlement and token standards | [`../ecosystem/11-web3-network-economy.md`](../ecosystem/11-web3-network-economy.md) |

## 3. Smart Contract IR vs System IR

**Separate, by decision D22.** System IR composes and references on-chain
contract capabilities by pinned identifier; Contract IR is target-independent
(generic semantic core + per-VM extensions) and governs generated source traceability.
Owner: [`web3-smart-contract-ir.md`](web3-smart-contract-ir.md), schema + gate
under [`contract-ir/`](contract-ir/).

## 4. LayerZero — optional interoperability provider

LayerZero V2 concepts are verified (OApp, OFT, Endpoint, DVNs, Executors,
`lzRead`, channels, fee lifecycle, message lifecycle) in
[`web3-layerzero-interop.md`](web3-layerzero-interop.md). LayerZero is an
**adapter**, never the interop plane; its configuration lives in
provider-specific manifests, and every route requires explicit verification and
security configuration.

## 5. Tokenization surface (future, optional)

ERC-20 · ERC-721 · ERC-1155 · ERC-4626 · ERC-8004 · Agent Identity ·
Intelligence Access Rights · Usage Rights · Licensing · Revenue Attribution ·
Staking Research · Escrow · Governance. These are cataloged, not adopted — no
token standard is pinned and none may gate the MVP.

## 6. Constraints (non-negotiable)

Token-agnostic architecture · no mandatory native token · no assumption that
token price equals Intelligence value · no direct private-key access for
Agents · no autonomous high-risk mainnet signing · no blockchain implementation
in MVP. Web3 decisions bookkeeping lives in
[`decision-status-register.md`](decision-status-register.md) (W3-IR … W3-SIGN).