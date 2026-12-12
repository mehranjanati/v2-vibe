# Data and Historical Learning Architecture (CANONICAL)

> **Status:** introduced with Master Architecture alignment **D23** (PROPOSED,
> 2026-12-12). This file is the single map of the historical/data side of the
> platform — it consolidates owners that already exist and names the Outcome
> Registry concept; it creates no new store.

## 1. Purpose

Controlled Intelligence Evolution cannot work without a trustworthy historical
record that separates **operational memory** (what a running Intelligence
holds) from **historical learning data** (what the platform retains to
evaluate and improve). This file owns the historical side.

## 2. Domains

| Domain | What it records | Canonical owner / status |
|---|---|---|
| Historical Data Layer | retained run/output history, agent and space history | [`memory-provider.md`](memory-provider.md), [`evaluation-and-evolution.md`](evaluation-and-evolution.md) |
| Event Ingestion | typed, provenance-carrying events into the layer | [`event-envelope.md`](event-envelope.md), [`durable-event-delivery.md`](durable-event-delivery.md) |
| Data Provenance | origin and lineage of every retained record | [`event-envelope.md`](event-envelope.md), lineage tables (`generations`, `generation_audits`) |
| Performance Store | durable run/step results and rollups | execution contract C18, `backend/pkg/metering` |
| Evaluation Results | per-layer verdicts, datasets, digests | [`evaluation-contract.md`](evaluation-contract.md) |
| Outcome Registry | the first-class Outcome records (model only) | [`outcome-and-performance-model.md`](outcome-and-performance-model.md) |
| Evolution Knowledge | proposals, reviews, promotions, rollbacks, audit | [`candidate-lifecycle.md`](candidate-lifecycle.md), [`promotion-and-rollback.md`](promotion-and-rollback.md) |

## 3. Invariants

- **Tenant isolation** — every retained record carries tenant context; no
  cross-tenant access is representable.
- **Consent and ownership** — data is retained and used for evolution only per
  tenant consent; the platform owns storage, tenants own data (D5 rule:
  orchestration vendors never own business data).
- **Storage abstraction** — providers are replaceable; no new vector/relational
  store without workload evidence + ADR (strategy storage rule).
- **Durable vs best-effort** — performance/outcome/metering read durable
  results only, never fire-and-forget logs (D16 C18).
- **Provenance end-to-end** — every record is attributable to a run, an
  Intelligence version, and a tenant.

## 4. Evolution loop the data serves

Historical Data → Evaluation → Performance Analysis → Improvement Proposal →
Multi-Agent Review → Controlled Change → Testing/Validation → New Intelligence
Version. Manual, scheduled, and controlled-autopilot evolution are all
supported; **unreviewed changes never reach production**
([`evaluation-and-evolution.md`](evaluation-and-evolution.md)).

## 5. Status honesty

Only lineage tables + metering seed + the memory/event provider contracts exist
today (DESIGNED/PARTIAL). The Outcome Registry and the evolution knowledge
store are model-only. See [`../DEV_STATUS.md`](../DEV_STATUS.md).