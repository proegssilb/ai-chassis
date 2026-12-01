# Summary
Tool orchestration sits in middleware, which never interacts with the inference backend: it sees the IR the engine hands it, and the backend sees only what the adapter translates. So when a middleware needs to know whether the current backend supports native tool calling (emit structured `tool_call` blocks, honor a `tools` list) versus only plain text — which changes how it writes prompts and whether it parses tool intent out of text — there is no channel that tells it. This matters because the design is deliberately capability-blind at engine level (ADR 0001 keeps the IR backend-agnostic; ADR 0005's "middleware is middleware": the chassis cannot know what anything *is*), while the IR's LCM rule already presumes `tool_call` survives every backend.

# Close When
A capability-discovery channel is defined: where backend capability facts live (adapter-declared? TOML-declared? IR envelope?), how they reach middleware on the request path, and whether the engine validates the IR against them.

# Details
Candidates:
- **Adapter-declared, engine-announced**: each backend adapter declares its capabilities to the engine; the engine exposes them to middleware on the wire — plausibly in the `Begin` event of the 0005 stream contract, which is already the per-document preamble where middleware decides participation.
- **Deployer-declared in TOML** (feeds 0013): the system definition states backend capabilities alongside the backend connection; simplest, but drifts from reality and duplicates adapter knowledge.
- **No discovery**: middleware probes behaviorally (e.g. include a `tools` list, see if `stop_reason: tool_call` comes back) or is written capability-agnostically (always parse text). Works with zero contract surface, but wastes a backend turn on probe loops and makes behavior depend on model quirks.

Tension to respect: per ADR 0001, the IR must not become vendor-capability-aware; a capability advertisement is metadata *about* a backend, not a vendor concept leaking into the IR. ADR 0001's "unsupported on this backend" adapter behavior is currently undefined and is likely the same decision.

Related: 0002 (what the contract carries), 0005 (`Begin` as announcement point), 0013 (TOML backend-connection section), ADR 0001 (LCM rule, adapter boundary).

# Conversations
- **2026-12-01** — Raised in architectural review. Defused as *not* an engine concern: tool-call handling is middleware-level, and a capability-blind engine is consistent with the design. Survives as a real gap because the tool middleware interacts with the backend only through the engine/adapter, and nothing defines how backend tool-calling capability reaches it.
