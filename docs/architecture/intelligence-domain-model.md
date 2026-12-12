# Intelligence Domain Model (CANONICAL)

> **Status:** introduced with Master Architecture alignment **D23** (PROPOSED,
> 2026-12-12). This file names and models the six Intelligence forms; which of
> them become first-class manifest/IR kinds versus compositions of existing
> kinds is open for Architecture Review (O36). Identity and the System IR are
> unchanged.

## 1. Definition

**Intelligence** is a versioned, published, composable artifact that the
platform can create, discover, evolve, execute and monetize. Following decision
D7 the platform is the product and the System IR is the single representation;
following decision D10 the eight-product ecosystem is built from these forms
through shared contracts, not from isolated systems.

## 2. The six forms

| Form | Definition | Composes | Canonical owner |
|---|---|---|---|
| **Skill** | Reusable instruction/behavior package; extends what invoking Intelligence knows how to do; never executes code directly | Tools (capabilities) | [`../06-functions-and-tools.md`](../06-functions-and-tools.md), [`manifest-schemas.md`](manifest-schemas.md) |
| **Agent** | One runnable, role-bound Intelligence defined by the thirteen-part contract (identity, role, instructions, model, tools, skills, memory, knowledge, policies, I/O schemas, limits, evaluation) | Skill · Tool · model policy | [`../05-agent-runtime.md`](../05-agent-runtime.md), [`manifest-schemas.md`](manifest-schemas.md) |
| **Team** | A composition of Agents with delegation, roles and shared scoped context (e.g. coordinator/worker) | Agent | [`../05-agent-runtime.md`](../05-agent-runtime.md), [`../12-agentic-platform-strategy.md`](../12-agentic-platform-strategy.md) |
| **Workflow** | A structured, durable execution topology (steps, conditions, error policy) with a typed plan; an inspection/automation representation, never the primary creation surface | Steps → capabilities/Agents | [`system-ir.md`](system-ir.md), [`../ecosystem/06-runtime-and-execution-architecture.md`](../ecosystem/06-runtime-and-execution-architecture.md) |
| **System** | The complete, compiled, deployable Intelligence: the serializable form of the System IR v1 composed from the other forms | Agent · Team · Workflow · Skill · Tool | [`system-ir.md`](system-ir.md), [`manifest-schemas.md`](manifest-schemas.md) |
| **Application** | A tenant-facing product surface the platform generates and operates from the other forms; the App Builder output is its seed | System (+ reference workload) | [`../09-software-factory.md`](../09-software-factory.md), [`../DEV_STATUS.md`](../DEV_STATUS.md) |

## 3. Manifest and IR mapping

Today four manifest kinds exist as validated schemas + a docs gate:
**Agent, Skill, Tool, System** ([`manifest-schemas.md`](manifest-schemas.md)).
The System Manifest is the System IR v1 serialization
([`system-ir.md`](system-ir.md)). Team and Workflow are represented inside the
System IR (`spec.agents` delegation + `spec.topology`) rather than as separate
manifest kinds today; Application is the reference workload, not yet a manifest.
Whether Team/Workflow/Application should ever become standalone kinds is O36.

## 4. Composition, provenance, reuse

- Composition resolves a **versioned, immutable dependency closure**
  ([`composition-lock.md`](composition-lock.md),
  [`composition-resolver.md`](composition-resolver.md)); references are
  content-addressed `kind/name@version`, never raw paths.
- Provenance — publisher, license, and a reserved signature slot — travels with
  every manifest and must survive composition and redistribution.
- Intelligence must be **reusable, installable, composable, customizable and
  publishable**; discovery never grants execution (the MCP/registry trust rule,
  [`mcp-trust-slice.md`](mcp-trust-slice.md)).

## 5. Status honesty

Only the seed exists in code today: the Eino DeepAgent coordinator/coder/
reviewer team (a **Team** in App-Builder domain), the four manifest schemas +
System IR v1 as docs gates, and the workflow interpreter. The rest of the six
forms are DESIGNED/PLANNED — see [`../DEV_STATUS.md`](../DEV_STATUS.md).