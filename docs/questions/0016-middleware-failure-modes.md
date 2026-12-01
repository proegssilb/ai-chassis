# Summary

A single round trip is up to eight external-process invocations (request phase through N middleware, response phase back out), plus a backend call. Middleware will crash, hang, time out, return malformed IR, or lie (e.g. stamping provenance they weren't given). Nothing in the current design says what the engine does when any of that happens. Failure handling constrains the wire contract (0002) — a middleware can't be designed without knowing whether it must be idempotent, whether it will be retried, and what its failures do to the turn — so this needs answering alongside it, not after.

# Close When

For each failure class, the engine's behavior is decided and documented: what the client receives, what happens to the in-flight turn, and what is required of middleware authors. The requirements this imposes on the wire contract (0002) are written down.

# Details

Failure classes, by phase:

- **Request-phase middleware failure** (crash / timeout / malformed output): does the turn die, does the engine skip the layer (fail-open), or fail-closed? Skipping a layer silently changes the system's semantics — probably unacceptable; but is the alternative any better when the layer is, say, the safety filter?
- **Response-phase failure, mid-unwind**: the request already succeeded at the backend; the turn may be several loops deep (§3.5). Abandoning the turn wastes the backend call; returning a partial response leaks un-mutated content past middleware that was supposed to see it (e.g. a redaction layer).
- **Timeouts**: per-hop? per-turn? Whose clock — engine or middleware-declared? A memory middleware may legitimately take seconds; a rate-limiter must be milliseconds.
- **Malformed / hostile middleware output**: engine must re-validate the IR (provenance is engine-stamped per ADR 0001, so middleware-emitted envelopes are untrusted input). What is the failure behavior on validation failure?
- **Recursion-loop failure** (§3.5): where does a failure in loop N of a multi-loop turn leave the turn? Interaction with 0008 (termination) and 0007 (heavy/light recursion).
- **Backend failure**: partial response / stream cut mid-generation; adapter-level mapping to IR.
- **Middleware that is down before the turn starts**: fail fast at request entry vs discovering it at layer k.

Sub-questions that shape the wire contract (0002): does middleware need to be idempotent (retryable)? Does the engine retry at all? Is there a per-middleware failure policy field in the TOML (feeds 0013)?

Related: 0002 (wire contract), 0007/0008 (loop failures, termination), ADR 0001 (engine-stamped provenance implies IR re-validation).

# Conversations

- **2026-12-01** — Raised in architectural review: eight external hops per round trip makes middleware failure a normal operating condition, not an edge case; the answer constrains 0002, so it belongs in the same conversation.
