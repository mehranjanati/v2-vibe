# Independent Architecture Review — Skill and Tool Reader Design

> **Status:** `review` (2026-12-13) — an **independent architecture review only**,
> produced by mission `VIBE-M0-READER-INDEPENDENT-REVIEW-001`. This is **not** an
> ADR, **not** an acceptance decision, and it **authorizes no implementation**.
> It reviews the planning package in
> [`skill-tool-reader-architecture.md`](skill-tool-reader-architecture.md)
> against the live repository, records a claim-by-claim verdict, and hands PROPOSED
> recommendations to the owner. No recommendation below is an owner decision; no
> implementation task is marked NEXT or authorized.
>
> **Guarding decisions (unchanged by this review):** D7 ACCEPTED · D15 ACCEPTED ·
> D16 ACCEPTED · D17 ACCEPTED · D18 ACCEPTED · D19 PROPOSED · D23 PROPOSED ·
> O24 OPEN · O25 OPEN · O26/O26a OPEN · O27 OPEN · O35 RESOLVED · O36–O39 OPEN ·
> O40 RESOLVED · ADI-ECO-002 BLOCKED. The planning document's own status block is
> preserved; this review changes no PROPOSED status into ACCEPTED.

## 1. Mission verdict

**CONDITIONAL PASS.**

The core architecture — per-kind `Skill`/`Tool` readers as siblings to
`agentmanifest`, shared `backend/pkg/ir` primitives instead of a new monolith,
admission-side gating through `composition.ParseAsset`, resolver-level
enforcement deferred to Registry Mode, and the ADI-FOUND-001a Go/JS parity
discipline — is **correct, repository-grounded, and the smallest viable design**.
It faithfully extends the already-implemented Agent-manifest gate without
changing any accepted decision or lock shape.

The PASS is **conditional** on three corrections before any implementation is
authorized:

1. **Skill `requires.capabilities` cardinality is mis-stated.** The document
   (§3.2, "≥1") claims at least one capability, but `skill.schema.json` imposes
   **no `minItems`** on `capabilities` — an empty array is valid. A Go reader
   that enforces "≥1" would **over-reject** and diverge from the JS gate (the
   exact ADI-FOUND-001a failure the design is meant to prevent).
2. **"Skill depends on Tools" is narrower than the schema.** The schema's
   `$defs/ref` grammar accepts **all six namespaces** inside
   `requires.capabilities`, not just `tool/`. "No Skill-to-Skill edge" is a
   design intent, not a schema-enforced rule; `extractRefs` would extract a
   `skill/…` capability as an edge. The reader must mirror the schema unless the
   schema is separately tightened.
3. **`validatedBy` (Q2) is proposed but never scheduled.** The roadmap (§9) and
   the proposed task list (§10) contain no task that implements the lock change;
   if Q2 is accepted the dependency graph is incomplete.

These are planning/documentation defects, not code defects; none requires
redesigning the reader boundary itself.

## 2. Repository baseline (verified)

| Item | Value | Evidence |
|---|---|---|
| Branch / HEAD | `main` @ `c25ccda` (matches mission baseline) | `git rev-parse` |
| Working tree | modified + untracked files as recorded in §1.1 of the planning doc | `git status --short` |
| `git diff --check` | clean | exited 0 |
| Only `.md` created by this review | `docs/architecture/skill-tool-reader-independent-review.md` | this file |
| No PROPOSED decision flipped | Q1–Q4 remain PROPOSED in the register | `decision-status-register.md` |
| No task marked NEXT | no proposed ID appears in `NEXT_EXECUTION.md` / `MASTER_BACKLOG.json` | grep returns none |

Skill reader: **NOT IMPLEMENTED**. Tool reader: **NOT IMPLEMENTED**. Lock:
`lockVersion` `1.0.0` (`backend/pkg/composition/lock.go`). Agent reader:
**IMPLEMENTED** (`backend/pkg/agentmanifest` + `composition.ParseAsset`).

## 3. Verified facts versus planning claims

Material claims from the planning document, checked against the repository.

| # | Planning claim | Repository evidence (path + symbol/schema) | Reviewer conclusion |
|---|---|---|---|
| C1 | System/Agent are dual-validated (Go + JS); Skill/Tool are JS-only today | `ir.Load`/`validate-system-ir.mjs`; `agentmanifest.Load` + `validate-manifests.mjs`; `source.go` runs `agentmanifest.Load` only for `KindAgent` | **VERIFIED** |
| C2 | Skill `requires.capabilities` is `ref` array, `uniqueItems` (and §3.2 adds "≥1") | `skill.schema.json` `requires.capabilities` has `items:{$ref}`, `uniqueItems:true`, **no `minItems`**; `required:[capabilities]` | **PARTLY FALSE** — "≥1" is not in the schema; empty `[]` is valid |
| C3 | "A Skill depends on Tools" / "capabilities → tool refs" / "no Skill-to-Skill edge" | `skill.schema.json` `$defs/ref.pattern = ^(agent\|skill\|tool\|model-policy\|knowledge\|eval)/…`; `source.go` `extractRefs` reads `requires.capabilities` without kind filtering | **OVERSTATED** — schema permits any namespace |
| C4 | `compatibility.agents` is not an edge | `source.go` `extractRefs` reads only `requires.capabilities` for skill | **VERIFIED** |
| C5 | Tool has no capability edges | `source.go` `extractRefs` `case KindTool` returns none | **VERIFIED** |
| C6 | `ir` exports APIVersion, SemverPattern, ApprovalClasses, Max* caps, Canonicalize | `ir/system.go`: `APIVersion`, `SemverPattern`, `ApprovalClasses` (4 classes), `MaxSlugLength`…, `Canonicalize` | **VERIFIED** (incl. `ir.ApprovalClasses` ≡ Tool `approvals[]` enum) |
| C7 | G1: `ir.slugProblem` and `agentmanifest.slugProblem` are two private copies | `ir/system.go` `func slugProblem`; `agentmanifest/agent.go` `func slugProblem` — both unexported | **VERIFIED** |
| C8 | G2: `ir.anyRefRe`, `composition.refRe`, `agentmanifest.refRe` re-derive the same grammar | `ir/system.go` `anyRefRe`; `composition/ref.go` `refRe`; `agentmanifest/agent.go` `refRe` — all `^(agent\|skill\|tool\|model-policy\|knowledge\|eval)/…@` + `SemverPattern` | **VERIFIED** (plus a narrower `ir.agentRefRe`) |
| C9 | G3: `ir.Load` and `agentmanifest.checkMetadata` duplicate metadata checks | `ir/system.go` `Load` inlines metadata checks; `agentmanifest/agent.go` `checkMetadata` | **VERIFIED** |
| C10 | G4: no reader/validation-policy identity token | neither `agentmanifest` nor `ir` carries a reader version (`composition.lock` has `CompilerVersion`, a different level) | **VERIFIED** |
| C11 | G5: `sideEffect`, `adapter.type`, `retry.backoff` enums exist only in the schema | only in `tool.schema.json`; absent from any Go package | **VERIFIED** |
| C12 | `ParseAsset` admits the Agent reader after existing checks; Skill/Tool not covered | `source.go` `ParseAsset` runs `agentmanifest.Load` only for `KindAgent` | **VERIFIED** |
| C13 | `NewBundledSource` runs no reader validation (ref grammar, kind fill, dedup only) | `source.go` `NewBundledSource` | **VERIFIED** |
| C14 | Resolver performs no per-kind validation; `E_ASSET_INVALID` = "not canonicalizable JSON" | `resolve.go` `Resolve` checks grammar/publisher/secret/canonicalization only | **VERIFIED** |
| C15 | Lock digest is `sha256:` over canonical bytes; `lockVersion` `1.0.0` | `lock.go` `DigestBytes`, `LockVersion` | **VERIFIED** |
| C16 | `lockVersion` MINOR = optional field, "old locks stay readable"; MAJOR = dual-read/transformer | `composition-lock.md` §12 | **VERIFIED** |
| C17 | Production bundle goes through `LoadBundledSource` → `ParseAsset` | `bundle/bundle.go` `New()` → `composition.LoadBundledSource`; `cmd/main.go` calls `bundle.New()` | **VERIFIED** |
| C18 | `NewBundledSource` is only load-bearing for reserved catalogs/tests today | call sites are `resolve_test.go`, `snapshot_test.go`, `workflows_produce_test.go`, `source_test.go` (tests only) | **VERIFIED — not production-load-bearing today** |
| C19 | "lockVersion stays 1.0.0 until validatedBy is added, then 1.1.0 (MINOR)" | consistent with `lock.go` `LockVersion` and `composition-lock.md` §12 | **VERIFIED** |
| C20 | Prior review's "MINOR requires dual-read window" | `agent-intelligence-validation-review.md` §10 says MINOR is "requiring the documented dual-read window" | **FALSE** — §12 assigns dual-read to MAJOR; MINOR is "None; old locks stay readable" |

## 4. Review of Q1–Q4 (decision matrix)

Recommendations are reviewer positions, **not** owner decisions.

| Q | Topic | Reviewer recommendation | Rationale |
|---|---|---|---|
| Q1 | Admission-only vs admission + resolver enforcement | **ACCEPT admission-only**, thin shared seam; resolver-level enforcement DEFER to Registry Mode | Matches the live boundary (`ParseAsset` is admission-only; `Resolve` is structural). Re-validating at resolve duplicates bundled-mode work and muddles the resolver's contract. |
| Q2 | `validatedBy` in the lock; MINOR bump | **DEFER** (concept accepted, implementation deferred) | Correct minimal field; MINOR is right per `composition-lock.md` §12. But it changes the lock digest/golden lock/snapshot chain and **is not scheduled** (§9/§10). Do not gate Skill/Tool readers on it. |
| Q3 | Shared primitives vs `manifestbase` vs monolith/framework | **ACCEPT shared `ir` primitives; REJECT `manifestbase`; REJECT generic framework** | `ir` already owns the shared grammar/caps/canonicalizer; a new package adds a dependency edge for no correctness gain. A generic validation framework re-implements JSON Schema (declared non-goal). |
| Q4 | Go/JS parity level | **ACCEPT** ADI-FOUND-001a parity discipline | Shared schema + shared fixtures + shared positive control is the proven, settled discipline (`ir`↔`validate-system-ir.mjs`; `agentmanifest`↔`agent.schema.json`). |

## 5. Lock and `validatedBy` analysis

**Four identities are correctly separated** by P11: asset bytes (digest), reader
identity+version (`validatedBy`), validation-policy version (which rules), and
provenance evidence (`publisher`, future W3.1). This separation is sound.

**`validatedBy` as an optional per-`resolvedClosure[]` field is the right minimal
addition.** `ClosureEntry` (`lock.go`) today carries
`ref/kind/publisher/digest/requestedBy` and no validity fact; recording "who
decided these bytes valid + at what reader version" makes validity first-class
and reproducible — exactly what `agent-intelligence-validation-review.md`
finding 6 argues for.

**`lockVersion` MINOR is the correct classification** per `composition-lock.md`
§12 ("Adding an optional field → MINOR; None; old locks stay readable"). The
prior review document (`agent-intelligence-validation-review.md` §10) states the
opposite — "MINOR … requiring the documented dual-read window". That is a
**factual error in the prior artifact**: §12 reserves the dual-read window /
transformer for **MAJOR** (changing a field's meaning or making one required, or
a digest-algorithm change), not for additive optional fields. The planning
document's Q2 fine print ("dual-read not required for an additive optional
field") is the correct reading. The error should be corrected in the prior
document when next touched; it is out of this review's allowed-change scope.

**Two consequences the planning document under-weights:**

1. **The lock digest and golden lock change when `validatedBy` lands.** The lock
   digest (`lock.go` `Digest()`) covers the whole canonical lock minus
   `generatedAt`. Adding `validatedBy` and bumping `lockVersion` to `1.1.0`
   changes the digest of a re-resolved closure, and the snapshot id is the lock
   digest (`snapshot.go`: snapshot_id = lock digest), so snapshots that predate
   the change do **not** verify byte-identically against a re-resolution. This is
   the natural consequence of a MINOR format revision, but it is a
   **reproducibility break** to call out (old snapshots remain *readable*, they
   do not *re-resolve to the same digest*). §8.2's "golden lock byte-identical"
   assertion holds only while Q2 is unimplemented.
2. **No task exists to do this work.** The roadmap S2–S7 and §10 task IDs contain
   no `validatedBy`/lock-migration task. If the owner accepts Q2, it needs its
   own task, sequenced after S5 and before S7, with an explicit golden-lock
   regeneration and snapshot-compat note.

**Recommendation:** Keep `validatedBy` as a PROPOSED, documented field shape, but
**DEFER** its implementation. It is not a prerequisite for Skill/Tool readers.
When eventually authorized, it must be its own scheduled task (MINOR bump,
golden-lock regeneration, reproducibility note) — not folded into the reader
missions.

## 6. Package and source-boundary architecture

### 6.1 Shared-primitive boundary (Q3)

Extract **G1–G3 only** into `backend/pkg/ir` (already the home of
`SemverPattern`, `ApprovalClasses`, `Max*` caps, `Canonicalize`, `APIVersion`):

- **G1** — export a slug validator (e.g. `ir.ValidateSlug(field, value)`
  wrapping the existing `slugProblem`). Two private copies (`ir.slugProblem`,
  `agentmanifest.slugProblem`) are contract duplication: a drift here would
  accept/reject divergently across kinds.
- **G2** — export the full-namespace ref grammar (e.g. `ir.RefPattern` /
  `ir.IsRef(s string) bool`), replacing the three private `refRe`/`anyRefRe`
  re-derivations. This closes the ADI-FOUND-001a divergence class.
- **G3** — export a metadata-envelope validator (e.g. `ir.ValidateMetadata` +
  a shared `ir.Metadata` type). The `Metadata` struct is byte-identical in `ir`
  and `agentmanifest`; sharing it removes a silent-drift risk on the envelope
  identity every kind depends on.

**Do not** introduce a `manifestbase` package. It would hold exactly what `ir`
already holds, add a new import edge for all three readers plus `composition`,
and provide no correctness benefit. The rationale for the extraction is **parity
correctness**, not line-count — the only justification that survives the "don't
abstract to reduce duplication" rule.

**Decouple G4** (reader/validation-policy version token) from S2. A reader
version token is *only* needed to give `validatedBy` a value; it belongs to the
`validatedBy` decision (Q2), not to the Skill/Tool reader extraction. Bundling
G4 into S2 would ship an unused token whose versioning semantics are undecided.

**G5 stays per-kind.** `sideEffect`/`adapter.type`/`retry.backoff` are
Tool-specific vocabularies; keep them in `toolmanifest`, exactly as proposed.

### 6.2 Source-admission and resolver responsibility model (Q1)

| Concern | Owner (today and after this work) | Notes |
|---|---|---|
| Turn bundled bytes into assets (admission validation) | `composition.ParseAsset` via `LoadBundledSource` | extend to `skillmanifest.Load`/`toolmanifest.Load`, after existing checks, preserving existing error wording |
| Per-kind schema-grade validation | `agentmanifest` / `skillmanifest` / `toolmanifest` | pure validators, no I/O/execution |
| Graph closure, digest, cycles, version conflict | `composition.Resolve` | unchanged; no per-kind validation |
| Lock/snapshot structural integrity | `composition` lock/snapshot | unchanged; digest over canonical bytes |
| Runtime authorization / grants / credentials | `mcp.Gate`, `activation`, `vault` | never the reader |
| Reserved catalogs (`model-policy`/`knowledge`/`eval`) | `NewBundledSource` (low-level, trusted) | unchanged; they have no v1 schema |

**`NewBundledSource` recommendation: RETAIN as a low-level trusted constructor,
RESTRICT by contract — do not deprecate now.** It is the only way to seed the
reserved catalogs (which have no schema) and to build hand-rolled test stubs; it
is **not** production-load-bearing today (production goes through `bundle.New()`
→ `LoadBundledSource` → `ParseAsset`; every non-test call site is a test). The
future-adapter risk is real but is a Registry-Mode concern (ADI-ECO-002,
BLOCKED). The cheapest concrete guard now, short of implementation, is a
**documented adapter contract** (P4) plus a test asserting production's only
bundle entry point is `LoadBundledSource`.

**Registry admission seam (challenge #8):** no shared `Validate(kind, bytes)`
seam should be built before Registry Mode. Agree in the contract now that any
registry adapter must route `agent`/`skill`/`tool` bytes through the per-kind
readers (or mark the asset "trusted-but-unverified" for resolver re-check);
implement the seam only when ADI-ECO-002 is unblocked.

## 7. Skill and Tool contract review

### 7.1 Skill

- **What exists:** `kind: Skill` is a single instruction document plus pinned
  capability refs — `spec.description` (1–500), `spec.instructions` (1–20000),
  `spec.requires.capabilities` (present, array, `uniqueItems`), optional
  `requires.agentApiVersion` (const `vibesdk/v1`), `compatibility.agents`,
  `compatibility.models`. **There is no payload/script/asset/permission field** —
  correctly stated by the planning document.
- **Correction required (cardinality):** `capabilities` has **no `minItems`**.
  The reader must accept an empty array; "≥1" must be deleted from §3.2.
- **Correction required (namespace):** `capabilities.items` is `$defs/ref`
  (full six-namespace grammar). "A Skill depends on Tools" is the *normative
  intent* of `manifest-schemas.md` and `composition-resolver.md`, **not** a
  schema constraint. The reader must mirror the schema (accept any pinned ref);
  if "tool-only" is desired, that is a separate schema MINOR + ADR.
- **Digest closure today is correct for the contract:** instructions ⊆ canonical
  bytes ⊆ digest, so a manifest-only digest covers everything behaviorally
  relevant. Sound and honest for v1.

### 7.2 Tool

- The document's field-by-field description matches `tool.schema.json`: required
  `description`, `inputSchema` (object), `outputSchema` (object), `permissions`
  (≥1, `resource:action`, `uniqueItems`), `tenant` (`isolation:"required"` +
  `contextKey`), `sideEffect` (`safe|external|irreversible`); optional
  `approvals` (shared 4-class vocabulary), `timeoutSeconds`, `retry` (`backoff`
  enum, `maxAttempts`), `idempotency` (`key`, `ttlSeconds`),
  `rateLimits.perTenantPerMinute`, `secrets` (`^vault:…`, no literal value),
  `adapter` (`type` enum + optional `server` ref/`toolName`), `provenance`
  (`commit`, `repo`). **VERIFIED.**
- `inputSchema`/`outputSchema` are free-form `type: object`; the reader should
  enforce "present, non-null, object (empty object valid)" and **not** interpret
  them as JSON Schema — matches `agentmanifest`'s `checkObject`. Correct.
- **Tool reader scope is correctly bounded** to declarative validation. A pure
  Tool reader can safely guarantee: shape, vocabulary, bounds, ref grammar,
  `vault:`-only credentials, and "schema validity ≠ authorization" (D18). It
  cannot — and must not claim to — guarantee tenant authorization, credential
  resolution, sandboxing, or execution policy; those stay with `mcp.Gate`,
  `activation`, and `vault`. Correct.

## 8. Go/JavaScript parity

- The planned parity discipline (§8.1) is identical to the proven
  `ir`↔`validate-system-ir.mjs` and `agentmanifest`↔`agent.schema.json` pairing
  (ADI-FOUND-001a). **ACCEPT.**
- The existing `agentmanifest` test infrastructure is real and suitable as the
  template: a positive control (`agent_test.go` `TestLoadAcceptsBundledAgent`)
  that refuses **over-rejection**, a negative-probe matrix
  (`TestLoadRejectsNegativeProbes`) that refuses **under-rejection**, a canonical
  round-trip test, and `composition/source_test.go` pins both directions at the
  `ParseAsset` seam against the real fixtures. The Skill/Tool readers must
  replicate all of these.
- **The parity contract must include the two schema-correctness corrections from
  §7** (no `minItems` on capabilities; full-namespace refs). Otherwise the Go
  reader is the over-rejecting side relative to the JS gate — the exact
  divergence ADI-FOUND-001a removes.
- **Shared negative vectors** should be one source of truth exercised by both the
  Go reader and `validate-manifests.mjs` so a drift is a failing `go test` +
  `docs:check`. Agreed; the planning document's §8.2 matrix is otherwise sound.

## 9. Security and supply-chain risk register

| # | Risk | Severity | Mitigation |
|---|---|---|---|
| R1 | Go reader over-rejects `capabilities: []` / non-tool capability refs vs JS gate | High | Mirror the schema exactly; delete "≥1" and "tool-only" from the doc; add a positive control that an empty-capabilities Skill parses |
| R2 | `NewBundledSource` bypass becomes load-bearing for a future adapter without validation | High (future) | Named low-level trusted constructor; future-adapter contract must route through readers (P4); raise in ADI-ECO-002 |
| R3 | `validatedBy` blindly added → lock digest/golden-lock/snapshot-chain break with no scheduled migration | Medium | DEFER; if authorized, dedicate a task with MINOR bump, golden-lock regeneration, reproducibility note |
| R4 | Prompt injection via untrusted `instructions`/`description` | Medium | Already bounded: reader treats as data; never executes; runtime/activation treats as prompt input only |
| R5 | Over-privileged Tool manifest grants authority | Medium | Already bounded: schema validity never grants execution (D18); `mcp.Gate`/`activation`/vault enforce at runtime |
| R6 | Literal secret smuggling | Low | `secrets` `^vault:…` grammar + `ScanForSecret` denylist backstop |
| R7 | Digest/canonicalization drift between Go and JS | Medium | Single `ir.Canonicalize`; shared fixtures; round-trip byte-identity asserted both sides |
| R8 | Double-decode in `ParseAsset` (resolver minimal struct + full reader) | Low | Correct and cheap at bundled scale; consolidation deferred, must not change refusal wording |
| R9 | Resource exhaustion from unbounded fields | Low | All fields bounded by schema (lengths/counts/ranges); reader does no I/O or execution |

## 10. Roadmap and dependency graph findings

**The three hard gates (G1 review → G2 owner decision → G3 authorization) are
correctly placed and correctly block S2–S7.** The planning mission does not
self-approve; no task is NEXT. VERIFIED.

**Finding 1 — `validatedBy` is unscheduled.** Q2 proposals appear in §5.3, §6,
and the register as PROPOSED, but no S2–S7 stage and no §10 task id implements
the lock change. If the owner accepts Q2, insert a dedicated task after S5 and
before S7.

**Finding 2 — G4 is mis-bundled into S2.** The reader-version token belongs to
Q2, not to the shared-primitive extraction. Remove G4 from S2.

**Finding 3 — "OWNER DECISION Q1–Q4" should be splittable.** Q1/Q3/Q4 are
independent of Q2's lock/digest implications; the owner decision node should
permit deciding Q1/Q3/Q4 without waiting on Q2.

**Revised dependency graph proposal** (changes in bold):

```text
VIBE-M0-SKILL-TOOL-INTELLIGENCE-ARCHITECTURE-PLANNING-001  (DONE, docs-only)
  -> VIBE-M0-READER-INDEPENDENT-REVIEW-001                 (G1, this review)
     -> OWNER DECISION Q1, Q3, Q4                          (G2a — can precede Q2)
        -> IMPLEMENTATION AUTHORIZATION                    (G3)
           -> VIBE-M0-SHARED-VALIDATION-001  (S2 — G1..G3 only; G4 excluded)
              -> VIBE-M0-SKILL-READER-001    (S3)
              -> VIBE-M0-TOOL-READER-001     (S4)
                 -> VIBE-M0-READER-COMPOSITION-INTEGRATION-001 (S5)
                    -> [if Q2 authorized] VIBE-M0-LOCK-VALIDATEDBY-001 (lock MINOR + golden-lock regen)
                       -> VIBE-M0-READER-DOCS-CLOSEOUT-001 (S7)
     -> OWNER DECISION Q2 (validatedBy) — optional, independent, DEFERRED default
```

## 11. Owner decisions required

1. **Q1** — accept/reject admission-only + resolver-enforcement deferral.
2. **Q2** — accept/reject/defer `validatedBy`; if accepted, schedule a dedicated
   lock-migration task (not present today).
3. **Q3** — extract G1–G3 into `ir` (reviewer recommendation) and **not** a
   `manifestbase`; decouple G4.
4. **Q4** — accept the ADI-FOUND-001a parity contract, including the two schema
   corrections (§7: no `minItems` on capabilities; full-namespace refs).
5. **Schema intent for `requires.capabilities`** — confirm whether capabilities
   are intended to be any-pinned-ref or tool-only; if tool-only, that is a
   separate schema MINOR + ADR, not silently imposed by the reader.
6. **Explicit implementation authorization** — without it S2–S7 stay FUTURE.

## 12. Recommended next mission

**VIBE-M0-SKILL-TOOL-READER-CORRECTION-001 (docs-only):** fold the three
conditional-pass corrections into `skill-tool-reader-architecture.md` —
(1) correct the `capabilities` cardinality, (2) correct the capability-namespace
statement, (3) record the `validatedBy` scheduling gap and the §12 vs
prior-§10 migration-rule discrepancy. This is a planning/documentation
correction, **not** implementation, and it unblocks the owner decision by giving
the owner accurate premises for Q1–Q4. No reader code, schema, or lock change is
authorized by this recommendation.

## 13. Changed files and validation

- **Created:** `docs/architecture/skill-tool-reader-independent-review.md` (this
  file).
- **Changed:** nothing else. All pre-existing working-tree changes (the
  Go/D1 docs, `backend/pkg/composition/source.go`, `backend/pkg/agentmanifest/`,
  `backend/pkg/composition/source_test.go`, and the twelve modified `.md` files)
  are untouched.
- `git diff --check` — clean.
- No Go source, test, schema, manifest, migration, route, runtime, or
  configuration file was modified. No lock field, reader package, or `ParseAsset`
  change was made. All Q1–Q4 recommendations remain PROPOSED.

## 14. No-implementation confirmation

This review implemented nothing. It did not create `skillmanifest`/`toolmanifest`,
did not modify `ParseAsset` or `NewBundledSource`, did not add a `validatedBy`
lock field or bump `lockVersion`, did not extract shared IR primitives, did not
change `extractRefs`, and did not mark any implementation task DONE/NEXT. It
changes no accepted decision and leaves the planning document's PROPOSED statuses
intact. The only diff produced by this mission is this Markdown report.