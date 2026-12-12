# Outcome and Performance Model (CANONICAL)

> **Status:** introduced with Master Architecture alignment **D23** (PROPOSED,
> 2026-12-12). First-class **Outcome** is the concept this file formalizes; the
> code it grounds on is the `outcome_runs`/`outcome_run_steps` metering seed and
> the `spec.outcome` field of System IR v1 — already in the tree and recorded in
> [`../DEV_STATUS.md`](../DEV_STATUS.md). This file defines the model, not new
> runtime.

## 1. Outcome is a first-class entity

An **Outcome** is the formal record of whether an executed Intelligence
achieved the intent stated for a run. It is distinct from the run itself and
from the Intelligence version it exercised:

- **Intelligence version** — what was run (a pinned System IR closure).
- **Run** — one governed execution (the execution contract's unit, D16).
- **Outcome** — the measured result of that run against task-specific criteria.

One run produces at most one Outcome; an Outcome always points back to the
Intelligence version and the run that produced it, so evidence is replayable
and attributable.

## 2. Success criteria are task-specific

There is no universal "success". Each Intelligence carries evaluation rules
(dataset ref + thresholds) from which an Outcome's success criteria are derived
for the task at hand. Criteria are defined at creation time and evaluated at
run time, never retrofitted.

## 3. Outcome dimensions

A verified Outcome captures, at minimum:

| Dimension | What it records |
|---|---|
| Quality | did the result satisfy the stated intent (against the criteria/dataset) |
| Cost | tokens, run margin, and any capability cost, attributed per run/system |
| Latency | per-span durations and critical-path rollup |
| Reliability | attempt count, retries, delivery/durability behavior |
| Satisfaction | human feedback linked to the run |

## 4. Attempted vs verified

Attempted execution (a run finished, even `succeeded` at the transport level)
is **not** a verified Outcome. A verified Outcome requires evidence that the
task-specific criteria were met; otherwise it is `not_evaluated`/`unverified`
and is never reported as success (the evaluation discipline of
[`evaluation-contract.md`](evaluation-contract.md): `not_evaluated` is never
`pass`).

## 5. Evidence flows

Outcome evidence feeds three consumers, never by recycling a single blended
number:

- **Evaluation** — per-layer verdicts and promotion gates
  ([`evaluation-and-evolution.md`](evaluation-and-evolution.md)).
- **Reputation** — independently verified performance, kept separate from
  community reputation ([`../08-marketplace.md`](../08-marketplace.md)).
- **Monetization** — verified usage and outcome evidence is the accounting
  basis of the Vibe Economy
  ([`monetization-and-vibe-economy.md`](monetization-and-vibe-economy.md)).

## 6. Current implementation (honest status)

The Schema/IR already hold `spec.outcome` (System IR v1,
[`system-ir.md`](system-ir.md)) and the data layer already has
`outcome_runs`/`outcome_run_steps` plus the metering recorder
(`backend/pkg/metering`). What does **not** exist yet: no Outcome Registry
entity, no task-specific criteria evaluation pipeline, no verified-Outcome
lifecycle, no reputation/monetization consumer. Model only, until a task lands
it — see [`../tasks/DEPENDENCY_GRAPH.md`](../tasks/DEPENDENCY_GRAPH.md).