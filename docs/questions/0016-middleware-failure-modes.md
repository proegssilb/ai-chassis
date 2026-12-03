# Summary

A single round trip is up to eight external-process invocations (request phase through N middleware, response phase back out), plus a backend call. Middleware will crash, hang, time out, return malformed IR, or lie (e.g. stamping provenance they weren't given). Nothing in the current design says what the engine does when any of that happens. Failure handling constrains the wire contract (0002) — a middleware can't be designed without knowing whether it must be idempotent, whether it will be retried, and what its failures do to the turn — so this needs answering alongside it, not after.

# Close When

For each failure class, the engine's behavior is decided and documented: what the client receives, what happens to the in-flight turn, and what is required of middleware authors. The requirements this imposes on the wire contract (0002) are written down.

# Details

Failure classes, by phase:

- **Request-stream middleware failure** (crash / timeout / disconnect / malformed output): does the turn die, does the engine skip the layer (fail-open), or fail-closed? Skipping a layer silently changes the system's semantics and may be unacceptable for a safety filter.
- **Response-stream failure, mid-unwind**: the backend already responded and content may be partially committed. Abandoning the turn wastes the backend call; returning unmutated or partially mutated content can bypass redaction or other guards.
- **Connection loss and reconnection**: which active `stream_id` values can resume, which must restart, and how the engine prevents duplicate mutations after reconnecting to a stateless or load-balanced middleware instance.
- **Timeouts and liveness**: per-record, per-stream, per-hop, or per-turn? How do ADR 0004 `ping`/`pong`, buffering, and middleware-specific latency requirements interact?
- **Malformed or hostile output**: how the engine handles invalid JSONL, unknown event types, invalid paths/operations, stale stream IDs, invalid IR after a patch, and attempts to write engine-owned provenance or element IDs.
- **Recursion-loop failure** (§3.5): where a failure at one `step` leaves a multi-loop turn. Interaction with 0008 (termination) and 0007 (heavy/light recursion).
- **Backend failure**: partial response or stream cut mid-generation; adapter-level mapping to IR and the response event stream.
- **Middleware down before a turn starts**: fail fast at connection establishment versus discover the failure at layer k.

Sub-questions: must middleware be idempotent, and at stream or operation granularity? Does the engine retry records, streams, or turns? Are failure policies global or per middleware in TOML (0013)? What can be recovered after content has crossed ADR 0004's commit frontier?

Related: 0002 (contract acceptance), 0007/0008 (loop failures and termination), ADR 0003 (connection loss), ADR 0004 (events and commit frontier), ADR 0001 (IR validation and engine-owned provenance).

# Conversations

- **2026-12-01** — Raised in architectural review: eight external hops per round trip makes middleware failure a normal operating condition, not an edge case; the answer constrains 0002, so it belongs in the same conversation.
- **2026-12-02** — Generalized whole-IR hook failures to WebSocket/JSONL stream failures under ADRs 0003 and 0004: reconnect/resume, malformed records and mutations, per-stream idempotency, and commit-frontier recovery.
