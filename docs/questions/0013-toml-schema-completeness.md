# Summary
The TOML file must be a *complete* system definition (middleware graph + per-middleware config + backend connection) for export/import round-trip to be meaningful (DESIGN.md §3.1), but the minimum viable version for V1 is unscoped. Interaction with the recursion, substrate, and contract decisions above is unresolved.

# Close When
The V1 TOML schema is defined: which fields express the middleware graph, per-middleware config, backend connection, and (if relevant) recursion/termination policy (0008) — and an export → import round-trip test passes against it.

# Details
DESIGN.md §3.1 makes the TOML file "the portable definition of the system," and §4 makes export/import of a running system a V1 deliverable with a concrete test: export, hand to another instance, import, same behavior against the same example conversations. That requires the schema to capture: the ordered middleware stack (or graph, per 0006), each middleware's substrate (0001) and config, and the backend connection. Open sub-questions: does the schema carry recursion/termination policy (0008)? Does it carry per-middleware capability declarations (0004)? How does it express a backend that is itself a multi-provider gateway (DESIGN.md §6 composition with LLM gateways)? The minimum viable version is whatever makes the round-trip test pass; the complete version is whatever makes a handed-off system definition unambiguous.

# Conversations
- **2026-11-25** — DESIGN.md §7: "What does the TOML schema actually need to express to be a *complete* system definition (middleware graph + config + backend connection), and what's the minimum viable version of that for V1?" The round-trip test criterion is from DESIGN.md §3.1.
