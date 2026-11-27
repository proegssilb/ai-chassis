# Summary
How exactly middleware runs, and how ai-chassis communicates with it, is a choice with dependency, architectural, performance, and ecosystem considerations. The engine's job is invocation and pipeline composition, not implementing capabilities itself — so the substrate determines how expensive each capability is to stand up and how well it isolates (or doesn't).

# Close When
A substrate (or set of substrates) is chosen for V1 and the choice is recorded (an ADR or design section, per AGENTS.md). This is an architecture question — it closes when the path is chosen and recorded, not when a working end-to-end example demonstrates it. **Resolved 2026-11-27**: the path was chosen and recorded in [ADR 0002](../adrs/0002-connection-oriented-middleware-substrate.md), now Accepted. Expressing the endpoint in the TOML schema is tracked separately under 0013.

# Details
The engine does not run middleware in-process; each capability (RAG, MCP orchestration, memory, …) runs as a separate process the engine orchestrates (DESIGN.md §3.2). Candidate substrates:

- **Docker**: mature, well-understood isolation; heavyweight to stand up.
- **Docker compose**: lets a complex multi-container subsystem act as a single middleware, the most flexible in what complexity of middleware can be expressed.
- **Wasm/wasix**: lightweight, fast startup, sandboxed; limited language support and an immature ecosystem for arbitrary middleware logic.
- **Remote HTTP**: no isolation story of its own (relies on network boundaries); easiest to integrate and easiest to reuse existing services as middleware; requires more user setup.

**Resolution — [ADR 0002](../adrs/0002-connection-oriented-middleware-substrate.md) (Accepted).** Rather than picking a single substrate, the engine is *connection-oriented*: it treats every middleware as an **endpoint it can reach** and never cares how it is running. The user declares each middleware one of two ways: (1) a `file://`/`http(s)://` URL to a Docker compose file — the engine brings the stack up/down and connects (the cheapest end-to-end path, and it lets a whole multi-container subsystem act as one middleware); or (2) an already-running container, by name + port — the engine only connects and manages no lifecycle (the reuse-existing-services path). Both reduce to "connect to an address"; they differ only in who owns the lifecycle. Wasm is out of V1 (it is an embedded runtime, not a reachable endpoint).

**What remains open under the resolution:**

- **The wire contract (0002) is the binding constraint.** A "connection endpoint" implies some wire format; V1 will almost certainly use HTTP, but the engine must not assume the contract is HTTP-only. 0002 is what actually locks in how much substrate freedom survives and is the thing to decide next.
- **The compose sub-service (0013).** A compose file can declare many services; the TOML schema must name which service in the stack is the middleware's endpoint.
- **Isolation is delegated, not enforced.** A remote or already-running container carries its own isolation (or none); the engine does not enforce it. Known loss point.

# Conversations
- **2026-11-25** — Candidates with distinct setup costs: Docker (mature isolation, heavyweight), Docker compose (lets a whole subsystem act as one middleware), Wasm (lightweight, immature ecosystem), remote HTTP (no isolation of its own, easiest reuse of existing services). Argued for picking the cheapest path to a first working end-to-end example; none selected yet.
- **2026-11-26** — Proposed a resolution: rather than choosing one substrate, make the engine **connection-oriented** — every middleware is an endpoint the engine reaches, declared either as a URL to a Docker compose file (engine manages lifecycle) or as an already-running container name + port (engine only connects). This covers Docker, compose, and remote-HTTP with a single engine code path, and leaves Wasm out of V1 (embedded runtime, not a reachable endpoint). Recorded as [ADR 0002](../adrs/0002-connection-oriented-middleware-substrate.md) (Proposed); acceptance still pending, and the wire contract (0002) is now the binding constraint on how much substrate freedom survives.
- **2026-11-27** — ADR 0002 accepted. The substrate question is resolved: the engine is connection-oriented. This is an architecture decision (choosing the path, not a PoC proving it runs), so the question is now closed; the wire contract (0002) and the TOML endpoint schema (0013) remain as separate open items.
