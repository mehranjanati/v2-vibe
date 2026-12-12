# Master Architecture — VibeSDK Open Agentic Platform (CANONICAL)

> **Status:** `adopted` as an integration document (2026-12-12); the concepts
> it introduces are recorded as PROPOSED decision **D23** and are subject to
> Architecture Review. It changes **no** accepted decision, no task ID, and no
> implementation status.
>
> **What this file is:** the single, canonical map of the whole platform — the
> identity, the domain concept, the lifecycle that connects every capability,
> the layer model, the invariants, and the boundary to the optional future
> Web3 track. Every other architecture document owns *one region* of this map;
> this file owns the whole and points at those owners, it never restates them.

## 1. Identity (preserved, D7)

The product identity remains **VibeSDK Open Agentic Platform** (decision D7,
2026-11-15): an open, model-agnostic, self-hostable platform where users state
an **outcome** in natural language and the platform synthesizes, executes,
evaluates and evolves the agentic system that achieves it. One Canonical
**System IR** is the representation every creation path compiles to and every
runtime executes. The long-term eight-product ecosystem (decision D10) is a
capability/product architecture layered on top of this platform — not eight
isolated systems, and not a rebrand. See
[`../12-agentic-platform-strategy.md`](../12-agentic-platform-strategy.md),
[`../00-product-vision.md`](../00-product-vision.md),
[`../ecosystem/01-product-ecosystem.md`](../ecosystem/01-product-ecosystem.md),
[`../PRODUCT_THESIS.md`](../PRODUCT_THESIS.md).

## 2. Intelligence — the central domain concept

**Intelligence** is the unifying name for the reusable, versionable artifacts
the platform creates, composes, discovers, evolves and executes. "Agentic
system" is the subset that reasons and acts; "Intelligence" also admits
artifacts that are composed rather than prompt-driven. The six Intelligence
forms are Skill, Agent, Team, Workflow, System and Application; their
definitions and mapping live in
[`intelligence-domain-model.md`](intelligence-domain-model.md) (O35/O36 open the
naming and modeling questions for Architecture Review).

## 3. The Intelligence Lifecycle

These stages are **interconnected platform capabilities, not independent
products** — one loop a single artifact can traverse many times.

```mermaid
flowchart LR
    CREATE["Create"] --> DISCOVER["Discover"]
    DISCOVER --> EVOLVE["Evolve"]
    EVOLVE --> EXECUTE["Execute"]
    EXECUTE --> OUTCOME["Outcome"]
    OUTCOME --> MONET["Monetization"]
    MONET --> CREATE
```

| Stage | Meaning | Canonical owners |
|---|---|---|
| Create | Author Intelligence (NL or visual) into the canonical System IR | [`../12-agentic-platform-strategy.md`](../12-agentic-platform-strategy.md), [`../04-system-architecture.md`](../04-system-architecture.md), [`../06-functions-and-tools.md`](../06-functions-and-tools.md) |
| Discover | Publish, find, reuse and trust Intelligence | [`../08-marketplace.md`](../08-marketplace.md), [`../ecosystem/09-marketplace-architecture.md`](../ecosystem/09-marketplace-architecture.md) |
| Evolve | Learn from history, propose, review and promote new versions | [`evaluation-and-evolution.md`](evaluation-and-evolution.md), [`candidate-lifecycle.md`](candidate-lifecycle.md) |
| Execute | Run a resolved Intelligence closure on a durable runtime | [`../ecosystem/06-runtime-and-execution-architecture.md`](../ecosystem/06-runtime-and-execution-architecture.md) |
| Outcome | Measure whether execution achieved the stated intent | [`outcome-and-performance-model.md`](outcome-and-performance-model.md) |
| Monetization | Attribute and share value across the Vibe Economy | [`monetization-and-vibe-economy.md`](monetization-and-vibe-economy.md) |

## 4. Layer model

The platform is three capability layers, one execution plane, one outcome plane
and one economy, all bound by a shared invariant set.

**L1 — Create and Operate.** Natural-language creation, visual builder,
capability registry, tool/MCP integration, model selection, composition,
context/memory, agent execution, monitoring, versioning. Rule: NL and Visual
operate on the **same** System IR; composition is versioned and immutable;
provenance and licensing metadata survive composition. Owners:
[`system-ir.md`](system-ir.md), [`composition-lock.md`](composition-lock.md),
[`manifest-schemas.md`](manifest-schemas.md), [`model-gateway.md`](model-gateway.md).

**L2 — Discover and Earn.** Intelligence network and marketplace, creator and
agent profiles, discovery and search, performance leaderboards, verified
performance separated from community reputation, reviews, monetization and
revenue sharing. Rule: every published Intelligence has a discoverable profile;
community reputation is never conflated with independently verified
performance; creator attribution survives redistribution. Owners:
[`../08-marketplace.md`](../08-marketplace.md),
[`../ecosystem/09-marketplace-architecture.md`](../ecosystem/09-marketplace-architecture.md).

**L3 — Intelligence Evolution.** Historical data collection, evaluation,
performance analysis, improvement proposals, multi-agent review, controlled
updates, versioning, regression testing. Rule: operational memory is separated
from historical learning data; unreviewed changes never reach production.
Owners: [`evaluation-and-evolution.md`](evaluation-and-evolution.md),
[`candidate-lifecycle.md`](candidate-lifecycle.md),
[`promotion-and-rollback.md`](promotion-and-rollback.md).

**Execution Plane.** Intelligence runtime, routing (Intelligence/model/tool),
orchestration, policy engine, execution context, run snapshots, state,
cancellation, observability, outcome capture. It is **distinct from the control
plane**; Eino is the orchestration substrate; runtimes are replaceable
adapters; the plane is blockchain-independent. Owners:
[`../ecosystem/06-runtime-and-execution-architecture.md`](../ecosystem/06-runtime-and-execution-architecture.md),
[`run-snapshot.md`](run-snapshot.md),
[`adr-execution-provider-contract.md`](adr-execution-provider-contract.md).

**Outcome plane.** First-class Outcome entity linked to Intelligence versions
and runs, with task-specific success criteria and quality/cost/latency/
reliability/satisfaction dimensions, and a hard distinction between attempted
execution and verified success. Owner:
[`outcome-and-performance-model.md`](outcome-and-performance-model.md).

**Economy.** Native Vibe Economy, independent of blockchain, with economic
participants, models, dependency attribution and revenue distribution. Owner:
[`monetization-and-vibe-economy.md`](monetization-and-vibe-economy.md).

### Core invariants (normative, cross-cutting)

Canonical System IR · immutable dependency closure · versioned Intelligence ·
run snapshots · capability resolution · controlled activation · policy
enforcement · execution contract (D16 C1–C18) · tenant isolation · provenance ·
evaluation · controlled evolution. Each has a contract owner in this directory
and a validator where one exists.

## 5. Future Web3 architecture (LONG_TERM_STRATEGIC_TRACK_NOT_MVP)

Blockchain is an **optional** execution, ownership, identity and economic
domain available to Intelligence through explicit capabilities. It must never
become a mandatory dependency of Vibe Core. No blockchain implementation is in
MVP scope (D14); none of the Web3 decisions is accepted beyond the Smart
Contract IR separation (D22). Full boundary and domains:
[`blockchain-and-web3.md`](blockchain-and-web3.md).

## 6. Implementation honesty

This document describes the **target** architecture. Current reality is the
dual-plane App Builder reference workload and is documented only in
[`../DEV_STATUS.md`](../DEV_STATUS.md). A capability listed here is DESIGNED,
PARTIAL or PLANNED unless [`../DEV_STATUS.md`](../DEV_STATUS.md) records it as
verified. No capability is shown as implemented because the architecture
"could support it".