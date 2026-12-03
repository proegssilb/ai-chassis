# ADR 0004 — Streaming JSONL middleware request/response protocol

**Status:** Proposed

## Context

[ADR 0001](./0001-native-interchange-format-for-context-windows.md) defines the
request/response schema (IR), while
[ADR 0003](./0003-websocket-jsonl-middleware-connections.md) defines the
WebSocket/JSONL connection used to reach running middleware. Neither specifies
how middleware observes and changes an in-flight request or response.

Sending a complete IR document to each request-phase hook and returning a
complete response from each response-phase hook would force buffering and lose
token streaming. Passing vendor-specific chunks would instead leak backend
asymmetries into middleware, which ADR 0001 rejects.

## Decision (proposed)

Middleware communicates through **bidirectional state-sync events carried as
JSONL records**. The chassis and middleware maintain a shared view of growing
ADR 0001 IR documents; middleware receives document state and emits stream
policy and content mutations rather than returning a replacement document from
every hook.

### Document streams and identity

- Request and response payloads are **separate IR document streams**. Each
  stream starts with a `begin` record and ends through the stream operations
  below rather than through a dedicated terminal record.
- Every record has a `type` and an engine-assigned `stream_id`. The `stream_id`
  scopes protocol state and distinguishes interleaved streams on a connection.
- `begin` also identifies the document as `request` or `response` and carries
  the ADR 0001 identity fields: `user_id`, `conversation_id`, `turn_id`, and
  `step`. IR turn/step identity correlates logical request and response data;
  `stream_id` addresses an individual protocol stream. The exact cross-phase
  guarantees remain part of 0003.
- The request and response document bodies use ADR 0001's schema. Identity and
  other envelope metadata are established at `begin`; response envelope fields
  such as `stop_reason` and `usage` arrive last and cannot be emitted early.

Illustrative records (each line is one WebSocket text message):

```jsonl
{"type":"begin","stream_id":"stream-req-1","document":"request","user_id":"user-42","conversation_id":"conversation-abc","turn_id":"turn-abc123","step":1}
{"type":"content","stream_id":"stream-req-1","op":"append","path":"/messages/0/blocks/0/text","value":"What's the weather in Paris?"}
{"type":"policy","stream_id":"stream-req-1","op":"pass","path":"/"}
```

### State synchronization

The general mutation shape is **`(op, path, value)` against the growing IR
tree**. JSON Patch supplies the useful shape, but not the operation vocabulary:
streamed text needs append-style operations rather than repeatedly replacing a
whole string. Individual operations may omit `value` or add operands such as
`from`, `start`, and `end`.

The wire protocol synchronizes state; it does not perform middleware logic.
Detection, matching, redaction decisions, and similar computation run locally in
middleware against its synchronized view. The chassis composes mutations in
stack order, with per-path last-writer-wins semantics, and validates both the
operations and the resulting IR.

### Data-manipulation operations

Content records use the following operations. Paths use JSON Pointer syntax and
may address array elements by their stable internal IDs. Operations apply in
record and stack order to the current uncommitted value; an invalid target type,
path, or range is an error, not a no-op.

| Operation | Operands | Meaning |
|---|---|---|
| `add` | `path`, `value` | Create a map member or insert an array element. Array insertion precedes the addressed element; the path `/-` appends. |
| `remove` | `path` | Remove the addressed map member or array element. Removing an array element does not change other element IDs. |
| `replace` | `path`, `value` | Replace the complete addressed JSON value. Use this for numbers, whole-string replacement, and synthesized subtrees. |
| `move` | `from`, `path` | Move a value within the document. Within an array this reorders elements without changing their stable IDs. |
| `append` | `path`, `value` | Concatenate the string `value` to the end of the addressed string. This is the efficient operation for streamed text deltas. |
| `splice` | `path`, `start`, `end`, `value` | Replace the half-open string range `[start, end)` with the string `value`. An empty range inserts; an empty `value` deletes. |

`start` and `end` are zero-based Unicode code-point offsets into the string at
the time the operation applies. `0 <= start <= end <= length` is required.
Together, `append` and `splice` provide concatenation, insertion, deletion, and
substring replacement without resending the complete string.

Redaction is a concrete edit, not a pattern operation: middleware detects the
sensitive text locally, then emits `splice` to replace its span or `replace` to
replace the whole value. For example, this changes `Contact alice@example.com`
to `Contact [redacted]`:

```jsonl
{"type":"content","stream_id":"stream-resp-1","op":"splice","path":"/blocks/0/text","start":8,"end":25,"value":"[redacted]"}
```

Middleware must buffer the relevant path before sensitive content can be
committed if redaction must guarantee that the original text never escapes.
Neither `splice` nor `replace` can rewrite committed output. The protocol does
not evaluate regular expressions or search patterns on behalf of middleware.

### Stream-policy operations

| Operation | Meaning |
|---|---|
| `begin` | Chassis starts a request or response document stream and supplies its identity and metadata. Middleware allocates per-stream state and may immediately pass or buffer `/`. |
| `pass` | Middleware does not participate at the addressed path. `pass /` is per-document non-participation; silence means normal participation. |
| `buffer` | Chassis accumulates data at the addressed path and withholds it from the inner chain. Buffering `/` holds the whole document. |
| `flush` | Release buffered data and advance its commit frontier. |
| `buffer-abort` | Chassis cancelled a buffer, for example after exhausting its patience. |
| `block` | Prevent the addressed path from proceeding. Blocking `/` short-circuits the inner chain. |
| `break` | No more content is expected at the addressed path. |
| `lock` | The addressed path cannot be modified for the rest of the stream. |
| `ping` / `pong` | Chassis liveness check and middleware confirmation. A ping does not guarantee a timeout extension; ignoring it may shorten the timeout. |

There are no dedicated terminal operations. Buffering `/`, applying mutations,
and flushing `/` express whole-document replacement and middleware-triggered
recursion. Blocking `/` prevents inner layers from participating, sends `break`
to layers that already received content, runs the blocking layer's response
pass on an empty response, and then unwinds outer layers. Content already
committed before a response-phase block remains committed.

### Content and commit semantics

- Only the **uncommitted tail** is mutable. Buffering withholds a path, flushing
  commits it, and `lock` and `break` close it. Operations address only that open
  frontier.
- The data-manipulation operations cover strings, numbers, lists, and maps,
  including efficient string appends, redaction spans, synthesis, deletion, and
  reordering. Middleware can inject content-adjacent metadata that the chassis
  cannot observe, such as citation payloads.
- Every array is internally treated as an ordered dictionary whose elements have
  engine-assigned stable IDs. Immediate operations may use indexes; durable
  handles across edits use IDs. Reordering changes order, not element identity.
  IDs are stripped from serialized client and backend output.
- **Provenance is engine-owned, read-only synchronized state.** Middleware may
  inspect it for attribution, filtering, and stripping, but cannot write it.
  The chassis stamps provenance from observed emissions and mutations; its
  lifecycle representation remains open under 0011.
- Errors are separate from normal content termination. Before commit an error
  can replace the response cleanly; after commit it can only be reported after
  the partial content unless the response was buffered.

## Consequences

- Middleware sees backend-independent ADR 0001 data throughout the pipeline,
  including while that data is incomplete. It never needs to parse vendor chunk
  formats or serialized tool arguments.
- Streaming is the default, but middleware explicitly chooses buffering where
  whole-document reasoning or short-circuiting requires it. This makes the
  latency-versus-atomicity trade-off visible at each path.
- Middleware authors must understand both the IR and the state-sync protocol.
  The chassis must maintain per-stream state, stable element IDs, commit
  frontiers, validation, and composition across concurrent streams.
- A JSONL record contains a complete JSON value. Token-by-token streaming is
  represented by multiple records, not partial JSON within one record.
- Exact stream identity guarantees, reassembly across layers, failure handling,
  recursion policy, and client visibility of intermediate tool loops remain
  open; this proposal supplies the communication mechanism, not every policy
  built on it.

## Alternatives considered

- **Complete IR request/response documents per hook.** Easy to implement and
  reason about, but prevents incremental response delivery and repeatedly sends
  unchanged state. Rejected as the general protocol.
- **Raw backend chunks through middleware.** Preserves backend streaming but
  exposes vendor-specific shapes and makes uniform mutation difficult. Rejected.
- **Unmodified JSON Patch.** Its `(op, path, value)` model is useful, but
  replace-oriented operations are inefficient for string deltas and index paths
  are unstable across streamed structural edits. Its shape is retained and its
  vocabulary extended.
- **Regex or find-and-replace operations on the wire.** These would move
  middleware detection logic into the chassis and introduce pattern-dialect and
  streaming-boundary semantics. Middleware instead computes concrete spans from
  its synchronized view and emits `splice` or `replace` operations.

## Open items

- [0003](../questions/0003-two-pass-correlation-id.md) — exact request/response
  correlation guarantees under recursion and interleaving.
- [0004](../questions/0004-middleware-non-participation-signaling.md) — whether
  per-document `pass /` is sufficient without registration-time declarations.
- [0005](../questions/0005-streaming-through-response-phase.md) — reassembly
  across layers and client visibility of intermediate tool loops.
- [0006](../questions/0006-pipeline-shape-linear-vs-dag.md),
  [0007](../questions/0007-heavy-vs-light-recursion.md), and
  [0008](../questions/0008-loop-termination.md) — pipeline and loop policy above
  the communication mechanism.
- [0011](../questions/0011-provenance-rewrite-semantics.md) — the engine's
  provenance stamping and retention rules.
- [0014](../questions/0014-backend-capability-discovery.md) — additional backend
  capability metadata in `begin`.
- [0016](../questions/0016-middleware-failure-modes.md) — malformed events,
  timeouts, connection loss, retries, and partial-stream failures.
