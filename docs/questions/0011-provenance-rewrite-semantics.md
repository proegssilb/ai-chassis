# Summary
If middleware B rewrites or drops a block whose provenance names middleware A, what happens to the provenance — inherited, replaced, or merged? No rule is chosen.

# Close When
A provenance lifecycle rule is specified in ADR 0001 (or a follow-up): what happens on rewrite, on drop, on merge, on passthrough, and how the final context window reports its provenance to the client (if at all).

# Details
Middleware self-reported provenance is rejected as untrustworthy and redundant: the chassis observes which middleware emitted or modified each block at each stack position. ADR 0004 therefore allows middleware to inspect provenance for attribution, filtering, and stripping but rejects middleware writes to it. "Not middleware-writable" must not be read as "not visible to middleware."

The remaining decision is the chassis's stamping rule. Origin-only provenance is cheaper but loses audit after transformation. An append-only chain of custody (produce → rewrite → filter) makes "who put this text in here" answerable after arbitrary rewrites and subsumes inheritance/merge alternatives, but costs more storage and needs retention limits. Drop remains mechanical: the block's provenance leaves with it. Client-boundary visibility (0012) and system-block provenance (0010) remain related open decisions.

# Conversations
- **2026-11-25** — ADR 0001 open items list: "How `provenance` interacts with a middleware that rewrites or drops blocks it did not produce." The audit motivation was raised during the same discussion.
- **2026-11-26** — Decided the authorship half of the question: provenance is stamped by the chassis, never written by middleware (raised during 0005's streaming-op discussion). Middleware-authored provenance is untrustworthy and redundant — the engine observes every stack position a block passes through. The remaining question is the engine's stamping rule and its representation (origin-only vs chain of custody) plus client-boundary retention (0012) and system blocks (0010).
- **2026-12-02** — ADR 0004 clarified that provenance is read-only synchronized state, not absent from middleware communication. Retained origin-versus-chain lifecycle and retention as the unresolved question.
