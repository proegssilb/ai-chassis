# Summary
A response-phase pass that runs once on the full response is simple but kills token-by-token streaming to the client. A per-chunk pass preserves streaming but means middleware reasons about a partial, mutable response. A third option, a stream of IR block events (ADR 0001), keeps middleware shape-stable while preserving streaming, and is the leading candidate.

# Close When
The streaming model is chosen and specified in the middleware contract (0002): what the response phase sees (full response, chunk, or IR event stream), what it may mutate, and how the engine reassembles the client-facing response.

# Details

## Candidates
From DESIGN.md §3.3:
- **(a) Full response, once.** Simple and uniform, but no token streaming.
- **(b) Per chunk.** Streaming-friendly, but middleware sees a partial response and must reason about incrementally arriving blocks.
- **(c) IR event stream** (raised in the ADR 0001 discussion). Middleware filters, annotates and forwards a stream of IR block events. Streaming-friendly and shape-stable.

The objection to (c), that it pushes IR/schema knowledge into middleware, is accepted as a cost:
1. Any middleware is written for ai-chassis anyway, so it already carries contract knowledge.
2. Streaming through middleware is an ai-chassis-specific problem. Generic streaming middleware isn't a real use case, since about 90% of the time the stream can simply be buffered.

## Shape of option (c)
Middleware expresses its work as **(op, path, value) patches against the growing IR tree**. json-patch's op/path/value shape is right; its op set is not.

**Governing principle:** the wire format is **state sync, not the means by which middleware is written**. It keeps engine and middleware in agreement about the state of an in-flight response. Middleware logic, such as detection and matching, stays off the wire.

### Stream-policy ops (bidirectional)
| Op | Meaning |
|---|---|
| Begin | Chassis → middleware: a document stream is starting. This is the chance to allocate memory and to Buffer or Pass on `/` before any content flows. Sent for both the request and the response, which are separate documents. |
| Pass | Middleware doesn't care about this path. |
| Buffer | Chassis accumulates data on this path and stops it from proceeding through the chain. |
| Flush | Release a buffer. |
| Buffer-Abort | Chassis → middleware: the chassis ran out of patience and cancelled the buffer. |
| Block | Prevent a path from proceeding through the chain. On `/`, short-circuits the inner chain (see Terminal and envelope). |
| Break | No more content is expected for this path. The chassis can send this. |
| Lock | The path must not be modified for the rest of the stream. |
| Ping | Chassis -> middleware: verify liveness. Not guaranteed to extend timeouts, but ignoring ping will shorten them. |
| Pong | Middleware -> Chassis: Confirm liveness |

**Recursion (0007)** needs no extra machinery: buffer on `/`, issue modifications, flush on `/`. The hold is unconditional, so it has no release predicate. It ends on the structural event (loop resolution).

### Content ops
Response streaming is dominated by string appends, which is why json-patch's replace-shaped ops don't work as the basis for content. Re-syncing the whole value per delta is too chatty. A small typed vocabulary covers strings, numbers, lists and maps.

### Commit frontier and addressing
- **Only the uncommitted tail is mutable.** Rewriting after emission would need retroactive buffering. The frontier is per path: buffer withholds it, flush advances it, and lock and break close a path. Paths address only the open frontier of the tree.
- **Arrays are ordered dicts.** The cases that motivated this are streamed entity lists: block lists and tool_call/result. Each element carries a unique id that middleware addresses it by, and that id↔value association is dictionary structure, with a rearrangeable order. Consequences:
  - Mutations are keyed: replace, delete and move by id. Insert is add element plus order placement.
  - Reorder ops edit the order, not the elements.
  - Two addressing modes. Index works for ops issued now against shared current state. Id is for handles that outlive structural edits: in-flight deltas, buffered flushes, cross-event correlation. json-patch's index paths have exactly this flaw.
- **Serialization stays array-shaped.** Ids are per-element fields, stripped at adapter and client boundaries, so the client's world stays positional.
- **Scope:** every array is internally an ordered dict with engine-assigned ids. One rule, one code path. Arrays that are never edited element by element carry unused ids, at negligible cost, since ids never reach serialized output.

### Synthesis and annotation
- **Synthesize and reorder:** inject new blocks (citations, warnings) and reorder within the uncommitted window. Filtering alone isn't enough.
- **Annotation ops** are only for content-adjacent metadata the engine *cannot* observe, such as citation payloads on an open block.
- **Provenance is not on the wire.** The chassis stamps it from what it observes at each stack position (0011). Self-reported provenance is untrustworthy, because it only says what the middleware claims it did. It's also redundant.

### Terminal and envelope
There are no dedicated terminal ops.
- **`block /` is the short-circuit (0006).** The chassis turns every layer inside the blocking one into a no-op, sends Break to any inner layer that already received content (backend included), and runs the blocking layer's own response pass on an empty response. Then outer layers run as usual, and the chassis closes the stream. Example: Safety → Memory → Tool → Model → Tool → Memory → Safety becomes Safety → Safety. Content synthesized in the blocking layer's response pass is not blocked.
  - The same rule applies when the block is issued during the response phase. Already-committed content stays, the blocking layer's response pass may append, and the chassis closes.
  - **Setting `stop_reason` is the blocking middleware's job.** If it doesn't set one, a refusal looks like an empty response. That's the deployer's choice.
  - **Buffering is the blocking middleware's job too.** A request-phase filter that passes content through before deciding lets inner layers see partial content. That's a deployment choice, not a protocol gap.
- **Replace-whole-response** = buffer `/`, modify, flush `/`, the same pattern as recursion.
- **Errors** are the one terminal event the ops don't already cover, and the commit frontier limits them. Before commit, an error replaces the response cleanly. After commit, it can only be appended after partial content. Avoiding that is a buffering decision, made by the middleware at Begin.
- **Envelope fields** (`stop_reason`, `usage`) arrive last and can never be emitted early. Rewriting `stop_reason` is the hook into loop control (0007, 0008).

### Engine-side, not wire
- **Conflicts:** state-sync semantics give per-path last-writer-wins over stack order.
- **Detection:** middleware matches locally against the synced state, for redaction or guards. There is no in-band detect/match op.

## Still open
- **Reassembly:** does each middleware's view gate the next one's emission, or do all see the raw stream while the engine merges?
- **Tool-loop visibility (0007):** does the client see intermediate turns, or only the final answer once the loop resolves?
- **Concurrent turns:** multiple in-flight turns through one stack means a middleware must keep per-turn state separate — decided here, not separately: Begin is the per-document state-allocation point, and the ID it carries is the correlation key (0003) naming the turn a stream belongs to. What remains is what that ID must guarantee under interleaved streams (e.g. Buffer scopes, lock lifetimes) once 0003 defines it.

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