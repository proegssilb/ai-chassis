# Summary
The IR (ADR 0001) is also the V1 client API (DESIGN.md §4). Argued for exposing it as-is (one shape, less to maintain); argued against because `turn_id`/`step`/`provenance` are engine-internal concerns end clients shouldn't see. A thin public wrapper hiding engine-internal fields is the middle option.

# Close When
The public API surface is decided: the IR envelope as-is, a wrapper that hides engine-internal fields, or a separate client schema. The decision is reflected in the API design and the adapter boundary in ADR 0001.

# Details
DESIGN.md §4 requires an API surface client applications call instead of calling an inference provider. ADR 0001 now deliberately scopes itself to the canonical request/response schema rather than declaring that schema's public exposure. ADRs 0003 and 0004 concern middleware communication and do not decide the client API.

Exposing the IR as-is gives one shape but pushes engine and product identity into the public contract. `user_id` and `conversation_id` may be legitimate client inputs, while `turn_id`, `step`, and provenance may be engine-assigned output, debug-only data, or hidden implementation details. A wrapper adds a projection that must stay synchronized with the IR; a separate client schema is a third format alongside the IR and middleware event envelopes. The choice affects every downstream consumer, including minimal chat UIs.

# Conversations
- **2026-11-25** — ADR 0001 open items list: "Client API surface: the IR envelope as-is, or a thinner public wrapper hiding `turn_id`/`step`/`provenance` from end clients." Raised during the same discussion that established the IR as the client API.
- **2026-12-02** — ADR 0001 was scoped explicitly to the canonical request/response schema, leaving public exposure here. Added user/conversation identity ownership and response visibility to the decision.
