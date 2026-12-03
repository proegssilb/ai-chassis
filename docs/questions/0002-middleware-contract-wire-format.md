# Summary
The middleware invocation contract's wire-level shape is unsettled: one HTTP-uniform interface for every substrate, or a transport-independent schema with per-substrate adapters? The two-pass onion shape itself is settled (DESIGN.md §3.3); only the substrate-level encoding remains open.

# Close When
The substrate-level shape of the contract (HTTP-uniform vs. schema + adapters) is decided, and the decision is reflected in the middleware interface and (if relevant) the substrate choice in 0001.

# Details
The original framing of this question — HTTP-uniform versus a transport-independent schema — conflated two independent layers. HTTP/WebSocket/TCP is a transport choice; the IR and its event vocabulary are data and protocol choices. A shared schema can be carried uniformly over WebSockets.

The current proposal separates three concerns: [ADR 0001](../adrs/0001-native-interchange-format-for-context-windows.md) owns the request/response schema, ADR 0003 owns connections and JSONL framing, and ADR 0004 owns communication of in-flight request/response state. [ADR 0002](../adrs/0002-connection-oriented-middleware-substrate.md) remains limited to middleware lifecycle and reachability.

Both new ADRs are Proposed, so this question remains open. Failure behavior (0016), correlation details (0003), and endpoint configuration (0013) remain separately tracked.

# Conversations
- **2026-11-25** — Raised as the biggest open item in DESIGN.md §3.3: the two-pass shape is settled, the wire-level details are not; the choice interacts with the substrate decision in 0001 because it "determines how much freedom exists on the substrate question later."
- **2026-12-02** — Separated schema, transport, and application protocol. Proposed ADR 0003 for WebSocket/JSONL connections and ADR 0004 for bidirectional request/response state-sync events. The question stays open because both ADRs are Proposed.
