# Open Questions Index

Canonical tracker for design questions that are discussed but not yet
fully answered. Each question is its own numbered file in this directory
(see AGENTS.md, "Unanswered design questions → open questions").

Format of each file:

- **Summary** — what the question is and why it matters.
- **Close When** — the criterion for resolving it (empty while
  unstated).
- **Details** — the current state of the field around the question.
  *Not* append-only: rewrite it when the state of the field changes,
  so any agent can pick up the current state at any time.
- **Conversations** — *append-only* history: one dated
  (`YYYY-MM-DD`) summary of each discussion that argued the question.
  New arguments append; never overwrite an earlier entry.

While a question remains open, **Summary and Close When are stable**. Do not
rewrite them to follow evolving proposals or discussion; record that evolution
in Details. If architectural evolution makes the question entirely irrelevant,
close it unanswered with a clear justification instead of repurposing it.

The index table's "Question" column states the question itself in one
line — it is not a restatement of the filename.

## Questions

| # | Question | Status |
|---|----------|--------|
| [0001](./0001-v1-middleware-substrate.md) | How the engine runs middleware — resolved: connection-oriented (reach a URL-to-compose or a running container + port), per [ADR 0002](../adrs/0002-connection-oriented-middleware-substrate.md). | resolved |
| [0002](./0002-middleware-contract-wire-format.md) | Is the middleware contract one HTTP-uniform interface, or a transport-independent schema with per-substrate adapters? | open |
| [0003](./0003-two-pass-correlation-id.md) | How does a response-phase invocation identify the request-phase invocation it is the other half of? | open |
| [0004](./0004-middleware-non-participation-signaling.md) | How does a middleware declare "I don't participate in this hook"? | open |
| [0005](./0005-streaming-through-response-phase.md) | Does the response phase see the full response, per-chunk, or an IR event stream — while preserving streaming? | open |
| [0006](./0006-pipeline-shape-linear-vs-dag.md) | Is the stack strictly linear, a DAG, or branching — and how do short-circuits interact with unwinding? | open |
| [0007](./0007-heavy-vs-light-recursion.md) | Do triggered loops re-enter the whole stack (heavy) or only at the triggering layer (light)? | open |
| [0008](./0008-loop-termination.md) | How does a middleware-triggered loop terminate? | open |
| [0009](./0009-ir-block-type-inventory.md) | Which block types are first-class in the IR for V1 (e.g. `thinking`)? | open |
| [0010](./0010-ir-system-shape.md) | Is `system` a block list (so it can carry provenance) or a string? | open |
| [0011](./0011-provenance-rewrite-semantics.md) | What happens to a block's provenance when another middleware rewrites or drops it? | open |
| [0012](./0012-public-api-surface.md) | Is the IR the client API as-is, or does a thin wrapper hide engine-internal fields? | open |
| [0013](./0013-toml-schema-completeness.md) | What is the minimum TOML schema that makes export/import round-trip a complete system definition? | open |
| [0014](./0014-backend-capability-discovery.md) | How does tool-orchestration middleware learn the current backend's tool-calling capability, given it never interacts with the backend? | open |
| [0015](./0015-responsibility-inventory.md) | What conversation-adjacent responsibilities exist in a deployed AI product, and which layer (engine / middleware / adapter / client / deployer) owns each? | open |
| [0016](./0016-middleware-failure-modes.md) | What does the engine do when a middleware crashes, hangs, times out, or emits malformed output — in either phase, mid-unwind, or mid-loop? | open |

## Groups

- **Invocation contract & streaming** (DESIGN.md §3.3; proposed ADRs 0003 and 0004): 0002, 0003, 0004, 0005
- **Pipeline shape & recursion** (DESIGN.md §3.5): 0006, 0007, 0008
- **IR & client API** (proposed ADR 0001): 0009, 0010, 0011, 0012
- **Backend capability** (DESIGN.md §3.5; ADR 0001 adapter boundary and ADR 0004 `begin`): 0014
- **Substrate** (DESIGN.md §3.2): 0001 — resolved by [ADR 0002](../adrs/0002-connection-oriented-middleware-substrate.md)
- **System definition format** (DESIGN.md §3.1; ADRs 0002 and 0003): 0013
- **Identity & responsibility ownership** (ADRs 0001 and 0004): 0015
- **Failure handling** (ADRs 0003 and 0004): 0016
