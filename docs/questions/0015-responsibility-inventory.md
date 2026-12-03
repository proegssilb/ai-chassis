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

The engine is deliberately capability-blind: ADR 0004 provides a generic streaming protocol and cannot assume that any middleware is a memory system. Engine-owned responsibilities must therefore be generic (identity and envelope) rather than semantic (what counts as "a memory"). Memory-semantic decisions remain middleware responsibilities by construction.

ADR 0001's identity fields are part of every request and response envelope. ADR 0004 also places them in `begin`, making the engine the delivery channel to middleware without requiring each content patch to repeat them. This does **not** decide who creates or validates those values, how conversation lifecycle works, or whether clients see the fields directly (0012).

Related: 0003 (stream and turn correlation), 0011 (provenance on injected blocks), 0012 (client visibility and identity input), 0013 (deployer-declared policy), ADR 0001 (identity schema), ADR 0004 (identity delivery).

# Conversations

- **2026-12-01** — Raised in architectural review as design-shaking: the envelope has turn identity but nothing spanning turns. Counterpoint: the mechanism is trivial (two IDs); the real questions are who stamps identity and who owns lifecycle. Scope corrected on the same date: memory was the motivating instance, not the core question — the core question is the responsibility inventory itself, of which memory is one consumer.
- **2026-12-02** — Added user, conversation, turn, and step identity to ADR 0001 and its `begin` delivery in ADR 0004. Narrowed this question from missing schema/delivery to ownership, lifecycle, recall, retention, and consent.
