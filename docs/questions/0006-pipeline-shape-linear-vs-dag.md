# Summary
Is the middleware pipeline strictly linear, a DAG, or does it allow short-circuiting / fan-out — and how does short-circuiting (cache hit, rate limit) interact with a response phase that expects to walk back out through the stack it entered?

# Close When
The pipeline shape is decided and expressed in the TOML system-definition schema (0013); short-circuiting semantics are defined in the middleware contract (0002).

# Details
The §3.3 diagram is linear for simplicity. Real middleware stacks need at minimum: short-circuiting (a cache hit or rate-limit rejection stops the request before it reaches the backend — no response phase to unwind), and possibly branching/fan-out (e.g. two RAG sources queried in parallel, merged downstream). Each complicates the onion guarantee: a short-circuiting layer must still let outer layers' response-phase hooks run (they registered in, they expect out); a branching layer must define what "the response" means for the unwinding layers. DAG structure is a superset of both.

# Conversations
- **2026-11-25** — DESIGN.md §3.4 notes the stack shown is linear "for simplicity" and that whether the real model is strictly linear, a DAG, or allows branching/short-circuiting "is part of the open invocation-contract question above." DESIGN.md §7 repeats it as a tracked open question.
