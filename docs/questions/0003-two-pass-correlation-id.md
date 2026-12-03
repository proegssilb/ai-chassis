# Summary
A middleware's response-phase call must identify itself as the other half of its own earlier request-phase call, when the two are separate invocations of a separate external process. Minimum requirement: an invocation/turn ID threaded by the engine through both calls.

# Close When
The correlation mechanism is defined in the middleware contract (0002) — what ID(s) the engine threads, where they appear in the request/response, and what they mean under recursion (a turn may span several request/response pairs).

# Details
[ADR 0001](../adrs/0001-native-interchange-format-for-context-windows.md) proposes that a logical turn keeps one `turn_id`, each request/response pair has a one-based `step`, and matching request/response envelopes share both. [ADR 0004](../adrs/0004-streaming-jsonl-middleware-protocol.md) repeats that identity in `begin` and uses `stream_id` to address protocol state rather than overloading turn identity with stream routing.

This separates product identity (`user_id`, `conversation_id`), logical correlation (`turn_id`, `step`), and protocol-level stream addressing (`stream_id`). Still unresolved: whether request and response streams have distinct IDs and an explicit pair key, how middleware finds its own earlier request stream, and which guarantees survive heavy/light recursion (0007) or a reconnect (0016).

# Conversations
- **2026-11-25** — Argued that an invocation/turn ID threaded by the engine is the minimum; noted it is the difference between in-process objects (close over local state) and separate external processes (no such affordance). Interaction with heavy-vs-light recursion flagged as unresolved.
- **2026-12-02** — ADR 0001 added explicit user/conversation identity and clarified `step`; ADR 0004 added `begin` identity and per-record `stream_id`. Narrowed this question to the unresolved pairing, recursion, concurrency, and reconnect guarantees.
