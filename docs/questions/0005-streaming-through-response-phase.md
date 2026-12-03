# Summary
A response-phase pass that runs once on the full response is simple but kills token-by-token streaming to the client. A per-chunk pass preserves streaming but means middleware reasons about a partial, mutable response. A third option, a stream of IR block events (ADR 0001), keeps middleware shape-stable while preserving streaming, and is the leading candidate.

# Close When
The streaming model is chosen and specified in the middleware contract (0002): what the response phase sees (full response, chunk, or IR event stream), what it may mutate, and how the engine reassembles the client-facing response.

# Details

## Proposed mechanism

ADR 0004 now carries the candidate protocol previously developed here: separate request/response document streams, `begin` identity, `(op, path, value)` state synchronization, pass/buffer/flush/block/break/lock policy, typed content operations, stable internal array IDs, and per-path commit frontiers. Provenance is engine-owned read-only synchronized state; its lifecycle remains 0011. Correlation and per-stream state guarantees remain 0003, and non-participation declarations remain 0004.

These are proposals, not accepted decisions. ADR 0004 is the current IR state-sync candidate; the original choice among full-document hooks, per-chunk processing, and IR events remains open until a streaming model is selected.

## Reassembly across middleware layers

Two composition models remain:

- **Sequentially gated transformed streams.** Each middleware consumes the upstream view and its output gates emission to the next layer. This directly expresses onion ordering and makes each layer's mutations input to the next, but requires the engine to define buffering, ordering, and commit propagation at every hop.
- **Shared upstream observation with engine-side merge.** Multiple layers can observe content without waiting for a fully transformed upstream stream, while the engine merges their mutations. This may reduce avoidable serialization but makes conflict handling, causal ordering, stable IDs, and the meaning of each middleware's synchronized view substantially harder.

ADR 0004 currently proposes stack-order, per-path last-writer-wins composition, but that rule alone does not choose between these delivery models. The decision must define when content becomes visible to the next layer and when it crosses the client-facing commit frontier.

## Client visibility of intermediate loops

For middleware-triggered recursion (0007), the client API (0012) must expose either only the final response after loop resolution or intermediate responses as separate events. Exposing intermediate responses aids tool progress and debugging but makes loop structure part of the public contract; hiding it keeps a simple response API but requires engine buffering or filtering of intermediate content. This choice is independent of the middleware protocol's ability to stream every loop internally.

# Conversations
- **2026-11-25:** DESIGN.md §3.3 lists this as a direct consequence of the two-pass contract. The IR-event-stream option was added during the ADR 0001 discussion.
- **2026-11-26:** Downgraded the "pushes IR knowledge into middleware" objection. Middleware is ai-chassis-specific anyway, and streaming through middleware is an ai-chassis-only problem.
- **2026-11-26:** Proposed json-patch's op/path/value shape with a rewritten op set: pass/buffer/block, hold/continue, and typed content manipulation. A follow-up listed gaps. Kept from it: the commit frontier, stable ids, synthesize/reorder, terminal and envelope handling, and op class as a buffering declaration. Later reversed: detect/match ops, release predicates, and provenance annotation.
- **2026-11-26:** Set state sync as the governing principle. Detect/match moved off the wire, and per-path composition became last-writer-wins. Release predicates were rejected: the main hold case is recursion, which has no condition, so liveness comes from timeouts and heartbeats.
- **2026-11-26:** Moved provenance off the wire. The chassis stamps it, and middleware never writes its own. This reshapes 0011: inheritance/replace/merge becomes the engine's stamping rule. Annotations are limited to metadata the engine can't observe.
- **2026-11-26:** Defined the bidirectional stream-policy ops (pass, buffer, buffer-abort, flush, block, break, lock), replacing hold/continue. This makes the commit frontier per-path. Recursion was expressed as root buffer, modify, flush. Kept a small typed content vocabulary, because string appends dominate and whole-value re-sync is too chatty.
- **2026-11-26:** Settled that stable element ids make streamed entity lists ordered dicts with a rearrangeable order. An earlier attempt to distinguish them failed: id uniqueness is inherent, the issuer doesn't matter, and insertion order doesn't separate the models. The ids are needed for durable handles across structural edits, not for immediate ops.
- **2026-11-26:** Dropped the scalar-array exemption. For MVP, every array gets engine-assigned ids. Whether an array is "streamed and mutated" is a runtime property, not a type property, so the exemption would have meant two addressing paths and a judgment call about which arrays get which. Unused ids cost almost nothing.
- **2026-11-26:** Dropped dedicated terminal ops. `block /` is the short-circuit: the chassis turns inner layers into no-ops, sends Break to any that already received content, runs the blocking layer's response pass on an empty response, then closes. Abort is `block /`, and replace-whole-response is buffer/modify/flush. Errors remain, limited by the commit frontier. Setting `stop_reason` and buffering before a block are the blocking middleware's job. If it skips them, the deployer chose an empty-looking refusal or partial leakage.
- **2026-11-26:** Replaced op-class declaration with a Begin event. The chassis sends Begin to each middleware at the start of every document stream, request and response alike, since they're separate documents. Middleware replies with Buffer or Pass on `/` if it wants to, and silence means normal participation. Note: the chassis can't know what a middleware is: it can't tell Acme ScanTron 3000 whether is a safety filter or a memory system. Middleware is middleware.
- **2026-12-01** — Concurrency semantics folded in as a detail of this question rather than tracked separately: concurrent-turn separation lives in the same contract (Begin allocates per-stream state; the correlation ID of 0003 names the turn; last-writer-wins fixes cross-middleware composition).
- **2026-12-02** — Moved the proposed event vocabulary and state-sync mechanics into ADR 0004. Narrowed this question to reassembly across layers and client visibility of intermediate loops; moved correlation details to 0003 and non-participation to 0004.