# Summary

The engine currently defines responsibilities only implicitly: the IR carries `turn_id`/`step` (ADR 0001), and memory is listed as a middleware capability (DESIGN.md §3.2). Nothing enumerates which conversation-adjacent responsibilities *exist* in a real deployed AI product, which layer owns each, and how ownership is delegated. Memory surfaced this: a memory middleware cannot function without identity that spans turns, which no layer currently provides. But memory is one instance — the underlying question is the full responsibility inventory.

Candidate responsibilities (may be incomplete):

- **Turn correlation** — linking a response-phase call to its request-phase call (0003). Decided: engine-owned, via `turn_id`.
- **Conversation identity** — naming "which conversation is this request part of."
- **User identity** — naming "on whose behalf" the request runs; scopes what memory may be recalled.
- **Session lifecycle** — when a conversation begins/ends; whether conversations are engine resources or client-side fictions.
- **Persistence** — storing prior turns / derived memory; today purely middleware-internal.
- **Recall selection** — deciding *what* remembered material enters the context window for the current turn.
- **Recall surface** — *how* remembered material enters: middleware-injected blocks (provenance-stamped, so downstream middleware can attribute/strip) vs middleware-internal prompt assembly.
- **Retention & deletion** — how long anything persists, and how "delete this conversation/user" is delegated to whatever holds the state.
- **Disclosure & consent** — the product-level policy of whether the AI product remembers at all, and the deployer's means of stating it.

For each: the open question is which of engine / middleware / backend adapter / client / deployer owns it, and what the delegation mechanism is (envelope field, TOML declaration, middleware-internal choice).

# Close When

The inventory of conversation-adjacent responsibilities is agreed, each has an owner, and the delegation mechanism for the engine-owned ones is decided. Memory becomes buildable once identity and recall-surface are assigned.

# Details

Tension to respect: the engine is deliberately capability-blind (Question 0005 "middleware is middleware" line of reasoning; the chassis cannot know what any middleware *is*), so engine-owned responsibilities must be generic (identity, envelope) rather than semantic (what counts as "a memory"). Anything the engine stamps (identity) must live in the IR envelope and therefore feeds 0012 (public API surface). Anything memory-semantic (what to recall, how to store) belongs to middleware by construction.

Settled: whatever owns identity and session lifecycle, the **engine is necessarily the channel that communicates the resulting context to middleware** — middleware have no other route to that information. The open questions are therefore about *ownership and semantics* of identity, not about who delivers it.

Related: 0002 (what the wire contract carries), 0003 (turn correlation, the one decided case), 0011 (provenance on injected blocks), 0012 (envelope visibility to clients), 0013 (deployer-declared policy in TOML).

# Conversations

- **2026-12-01** — Raised in architectural review as design-shaking: the envelope has turn identity but nothing spanning turns. Counterpoint: the mechanism is trivial (two IDs); the real questions are who stamps identity and who owns lifecycle. Scope corrected on the same date: memory was the motivating instance, not the core question — the core question is the responsibility inventory itself, of which memory is one consumer.
