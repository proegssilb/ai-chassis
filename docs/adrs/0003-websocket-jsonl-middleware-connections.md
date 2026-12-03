# ADR 0003 — WebSocket JSONL connections to middleware

**Status:** Proposed

## Context

[ADR 0002](./0002-connection-oriented-middleware-substrate.md) decides how
middleware is run: the engine either manages a Compose stack or connects to
an already-running container. In both cases, lifecycle resolves to a reachable
endpoint. It deliberately does not decide how the engine communicates with
that endpoint.

The middleware contract needs ordered, bidirectional communication so request
and response data can flow without waiting for a complete document at every
layer. A separate HTTP request for each hook would make that streaming contract
awkward and would tie invocation lifetime to an HTTP request/response pair.

## Decision (proposed)

V1 uses **WebSocket connections carrying streaming JSON Lines (JSONL)** between
the engine and each middleware endpoint.

- The engine initiates the WebSocket connection to the endpoint identified by
  the system definition. For a Compose stack, that endpoint is the selected
  service and port; for an existing container, it is the configured container
  endpoint. This does not change who owns the process lifecycle under ADR 0002.
- Each record is a UTF-8 JSON object serialized as one JSONL line. One
  WebSocket text message carries one record. The WebSocket message boundary is
  the record boundary, so a JSONL line terminator is not significant on this
  transport. Binary frames and records split across WebSocket messages are out
  of V1 scope.
- The connection is an ordered, bidirectional message channel. It can remain
  open across requests and can carry multiple concurrently active document
  streams. Protocol identifiers, not connection identity, correlate records
  with request/response state.
- JSONL is only the record encoding. The request/response events and mutations
  carried by these records are defined by
  [ADR 0004](./0004-streaming-jsonl-middleware-protocol.md).

The WebSocket handshake uses HTTP, but the middleware contract is not a set of
HTTP hook endpoints. WebSocket is the V1 connection choice; the ADR 0004
message semantics should remain reusable over another ordered duplex transport
if one is added later.

## Consequences

- ADR 0002 remains concerned with substrate and lifecycle. This ADR begins
  where a middleware process is already running and an endpoint is reachable.
- The TOML endpoint configuration must identify enough information to construct
  the WebSocket endpoint, including the target service/container, port, and URL
  path where applicable (0013).
- Persistent duplex connections support streaming in both directions and avoid
  creating an HTTP request for every middleware event. JSONL records remain
  easy to inspect, log, and parse independently.
- Streaming happens **between** records, not by parsing a partial JSON value.
  A large record still occupies a whole WebSocket message, and WebSocket's
  ordered delivery can create head-of-line blocking between concurrent streams.
- Reconnection, timeouts, liveness, and behavior when either side emits an
  invalid record are failure-policy concerns tracked in 0016.

## Alternatives considered

- **One HTTP request per middleware hook.** Simple and familiar, but it favors
  complete request/response documents and makes bidirectional streaming and
  long-lived stream state more complicated. Rejected for the V1 proposal.
- **Chunked JSONL over ordinary HTTP.** Preserves JSONL and can stream in one
  direction per request, but coordinating simultaneous inbound and outbound
  document streams requires additional conventions. Rejected in favor of a
  native duplex channel.
- **Raw TCP carrying JSONL.** Minimal and fully bidirectional, but gives up
  WebSocket's standard handshake, message framing, and existing proxy/tooling
  support. Rejected for V1.

## Open items

- [0002](../questions/0002-middleware-contract-wire-format.md) remains open
  until this connection proposal and the ADR 0004 message protocol are accepted.
- [0013](../questions/0013-toml-schema-completeness.md) must express the
  WebSocket endpoint settings alongside the ADR 0002 lifecycle settings.
- [0016](../questions/0016-middleware-failure-modes.md) must define connection
  loss, malformed-record, timeout, and retry behavior.
