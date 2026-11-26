# Summary
If middleware B rewrites or drops a block whose provenance names middleware A, what happens to the provenance — inherited, replaced, or merged? No rule is chosen.

# Close When
A provenance lifecycle rule is specified in ADR 0001 (or a follow-up): what happens on rewrite, on drop, on merge, on passthrough, and how the final context window reports its provenance to the client (if at all).

# Details
**Current position (2026-11-26): provenance is stamped by the chassis, never written by middleware.** Middleware self-reported provenance is rejected as untrustworthy (it records what the middleware *claims* it did) and redundant (the engine observes which middleware emitted or modified each block at each stack position). This reframes the question: the lifecycle rule is not middleware behavior but the engine's **stamping rule** — how the engine records what it observed when a middleware passes, rewrites, drops, or merges blocks. Candidate representations: origin-only (the engine stamps the producing middleware) vs an append-only **chain of custody** the engine extends at each stack position that touched the block (produce → rewrite → filter). A chain makes "who put this text in here" answerable after arbitrary rewrites and subsumes the earlier inheritance/merge alternatives; origin-only is cheaper but loses audit after transformation. Drop stays mechanical: the block's provenance leaves with it. Provenance exists for downstream attribution, filtering, stripping, and audit, so the chain's retention/stripping policy at the client boundary remains open (0012), as does system-block provenance (0010).

# Conversations
- **2026-11-25** — ADR 0001 open items list: "How `provenance` interacts with a middleware that rewrites or drops blocks it did not produce." The audit motivation was raised during the same discussion.
- **2026-11-26** — Decided the authorship half of the question: provenance is stamped by the chassis, never written by middleware (raised during 0005's streaming-op discussion). Middleware-authored provenance is untrustworthy and redundant — the engine observes every stack position a block passes through. The remaining question is the engine's stamping rule and its representation (origin-only vs chain of custody) plus client-boundary retention (0012) and system blocks (0010).
