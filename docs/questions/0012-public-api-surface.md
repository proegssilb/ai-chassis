# Summary
The IR (ADR 0001) is also the V1 client API (DESIGN.md §4). Argued for exposing it as-is (one shape, less to maintain); argued against because `turn_id`/`step`/`provenance` are engine-internal concerns end clients shouldn't see. A thin public wrapper hiding engine-internal fields is the middle option.

# Close When
The public API surface is decided: the IR envelope as-is, a wrapper that hides engine-internal fields, or a separate client schema. The decision is reflected in the API design and the adapter boundary in ADR 0001.

# Details
DESIGN.md §4 puts "an API surface client applications call instead of calling an LLM provider directly" in V1 scope. ADR 0001 makes the IR that surface. Tension: `turn_id`/`step` let the engine correlate recursion loops and middleware passes — useful to the engine, opaque to a chat UI; `provenance` is middleware-internal metadata — useful for audit and debugging, not for a chat client rendering a message. Exposing them as-is gives one shape but pushes engine internals into the public contract; a wrapper adds a translation layer the engine must keep in sync with the IR; a separate client schema is a third format to maintain. The choice affects every downstream consumer, including chat UIs that DESIGN.md §6 explicitly allows to be "a minimal skin over ai-chassis."

# Conversations
- **2026-11-25** — ADR 0001 open items list: "Client API surface: the IR envelope as-is, or a thinner public wrapper hiding `turn_id`/`step`/`provenance` from end clients." Raised during the same discussion that established the IR as the client API.
