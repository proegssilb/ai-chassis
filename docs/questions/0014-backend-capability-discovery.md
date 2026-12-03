# Summary
Tool orchestration sits in middleware, which never interacts with the inference backend: it sees the IR the engine hands it, and the backend sees only what the adapter translates. So when a middleware needs to know whether the current backend supports native tool calling (emit structured `tool_call` blocks, honor a `tools` list) versus only plain text — which changes how it writes prompts and whether it parses tool intent out of text — there is no channel that tells it. This matters because the design is deliberately capability-blind at engine level (ADR 0001 keeps the IR backend-agnostic; ADR 0005's "middleware is middleware": the chassis cannot know what anything *is*), while the IR's LCM rule already presumes `tool_call` survives every backend.

# Close When
A capability-discovery channel is defined: where backend capability facts live (adapter-declared? TOML-declared? IR envelope?), how they reach middleware on the request path, and whether the engine validates the IR against them.

# Details
The engine remains capability-blind about middleware semantics: ADR 0004's protocol is generic and does not assume that any middleware is a tool orchestrator. ADR 0001 likewise keeps the IR vendor-neutral. Backend capability facts can nevertheless be protocol metadata about the selected backend rather than vendor concepts added to content blocks.

Candidates:
- **Adapter-declared, engine-announced**: each backend adapter declares capabilities to the engine; the engine exposes them in ADR 0004's `begin` record, which is already the per-document preamble where middleware decides participation.
- **Deployer-declared in TOML** (0013): the system definition states backend capabilities alongside the backend connection; simplest, but drifts from reality and duplicates adapter knowledge.
- **No discovery**: middleware probes behaviorally or is written capability-agnostically. This adds no contract surface but wastes backend turns on probes or makes behavior depend on model quirks.

ADR 0001's "unsupported on this backend" adapter behavior is undefined and should be decided with this channel. The new WebSocket/JSONL transport does not itself solve capability discovery; ADR 0004 supplies a possible announcement point.

Related: 0002 (transport and protocol acceptance), 0013 (TOML backend connection), ADR 0001 (schema and adapter boundary), ADR 0004 (`begin` metadata).

# Conversations
- **2026-12-01** — Raised in architectural review. Defused as *not* an engine concern: tool-call handling is middleware-level, and a capability-blind engine is consistent with the design. Survives as a real gap because the tool middleware interacts with the backend only through the engine/adapter, and nothing defines how backend tool-calling capability reaches it.
- **2026-12-02** — Corrected the stale ADR 0005 reference and mapped the proposal onto ADR 0004's lower-case `begin` record. Kept capability source and validation policy open.
