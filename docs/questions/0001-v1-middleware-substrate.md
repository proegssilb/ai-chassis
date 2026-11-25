# Summary
How exactly middleware runs, and how ai-chassis communicates with it, is a choice with dependency, architectural, performance, and ecosystem considerations. The engine's job is invocation and pipeline composition, not implementing capabilities itself — so the substrate determines how expensive each capability is to stand up and how well it isolates (or doesn't).

# Close When
A substrate (or set of substrates) is chosen for V1 and the first working end-to-end example (client → engine → middleware → backend → client) runs on it. The choice should be reflected in the TOML system-definition schema.

# Details
The engine does not run middleware in-process; each capability (RAG, MCP orchestration, memory, …) runs as a separate process the engine orchestrates (DESIGN.md §3.2). Candidate substrates:

- **Docker**: mature, well-understood isolation; heavyweight to stand up.
- **Docker compose**: lets a complex multi-container subsystem act as a single middleware, the most flexible in what complexity of middleware can be expressed.
- **Wasm/wasix**: lightweight, fast startup, sandboxed; limited language support and an immature ecosystem for arbitrary middleware logic.
- **Remote HTTP**: no isolation story of its own (relies on network boundaries); easiest to integrate and easiest to reuse existing services as middleware; requires more user setup.

The engine may end up supporting more than one substrate rather than picking a single one. For v1, the priority presented as the top consideration is "whatever's cheapest to get an end-to-end working".

# Conversations
- **2026-11-25** — Candidates with distinct setup costs: Docker (mature isolation, heavyweight), Docker compose (lets a whole subsystem act as one middleware), Wasm (lightweight, immature ecosystem), remote HTTP (no isolation of its own, easiest reuse of existing services). Argued for picking the cheapest path to a first working end-to-end example; none selected yet.
