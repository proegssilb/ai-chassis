# Summary
Is the middleware pipeline strictly linear, a DAG, or does it allow short-circuiting / fan-out — and how does short-circuiting (cache hit, rate limit) interact with a response phase that expects to walk back out through the stack it entered?

# Close When
The pipeline shape is decided and expressed in the TOML system-definition schema (0013); short-circuiting semantics are defined in the middleware contract (0002).

# Details
For a linear stack, ADR 0004 proposes that blocking `/` turns inner layers into no-ops, sends `break` to any inner layer that already received content, runs the blocking layer's response pass on an empty response, and then unwinds outer layers. A response-phase block preserves already-committed content and lets the blocking layer append before the stream closes.

That proposal addresses short-circuiting, not branching or fan-out. Parallel RAG sources and merged branches still need rules for document stream identity, response reassembly, commit frontiers, and which entered layers unwind. Those semantics may require ADR 0004 revision if the stack is not linear.

# Conversations
- **2026-11-25** — DESIGN.md §3.4 notes the stack shown is linear "for simplicity" and that whether the real model is strictly linear, a DAG, or allows branching/short-circuiting "is part of the open invocation-contract question above." DESIGN.md §7 repeats it as a tracked open question.
- **2026-12-02** — Moved the proposed linear short-circuit mechanism into ADR 0004 and narrowed this question to acceptance of that behavior plus the unresolved DAG/fan-out shape.
