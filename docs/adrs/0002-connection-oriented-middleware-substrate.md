# ADR 0002 — Connection-oriented middleware substrate for V1

**Status:** Accepted

## Context

DESIGN.md §3.2 commits to running every middleware as a separate process the
engine orchestrates, but leaves the *execution substrate* open (Docker,
Docker compose, Wasm, remote HTTP). The V1 scope asks for "at least one
working execution substrate … so the pipeline concept is real," and the
priority set for V1 is "whatever's cheapest to get an end-to-end working."

Picking a single substrate is an expensive, hard-to-reverse commitment: it
bakes the engine's mental model, its TOML schema, and its integration code
onto one way of running middleware, and it forecloses reusing existing
services. §3.2 already anticipates the engine may support more than one
substrate later.

## Decision

V1's substrate is **connection-oriented**: the engine treats every middleware
as an **endpoint it can reach**, and never cares how that middleware is
actually running. The user declares each middleware one of two ways:

1. **A `file://`/`http(s)://` URL pointing at a Docker compose file.** The
   engine brings the stack up (or down) on demand, and connects to it. This
   is the "cheapest end-to-end" path: a compose file already names the
   service, its image, and its port, so a middleware can be a whole
   multi-container subsystem acting as one middleware.
2. **An already-running container, by name and port.** The engine does not
   manage its lifecycle — it only connects. This is the reuse-existing-services
   path, and it keeps the door open for middleware running anywhere (another
   host, a different orchestrator, …) without the engine changing.

Both paths reduce to the same thing the engine actually does: **connect to
an address.** "Bring up a compose stack" and "connect to a running
container" differ only in who owns the lifecycle, not in what the engine's
invocation code looks like.

Note that these two modes require configuration settings that are not mutally exclusive in the
pipeline declaration. When running a compose file with multiple containers, the chassis needs to be
told which specific container out of the stack it's connecting to, which is the same configuration
settings as if the chassis was connecting to an already-existing container.

## Consequences

- **The engine stays substrate-agnostic.** It has one code path (connect +
  invoke) instead of per-substrate runtimes. Adding a substrate later is
  "declare how to reach it," not "teach the engine a new way to run."
- **Docker compose becomes the bring-up path, Docker the isolation story,
  and "already-running container" the reuse path** — all of §3.2's candidates
  are covered without the engine choosing among them. Wasm/wasix is
  deliberately out of V1: it does not fit the connection model (it is an
  embedded runtime, not a reachable endpoint), and it can be added later as
  yet another "how to reach it."
- **The TOML schema simplifies** (feeds 0013): each middleware's substrate
  is just an **endpoint** — a URL-to-compose-file (the engine manages its
  lifecycle) or a container name + port (the engine does not) — plus
  per-middleware config.
- **The isolation story moves to the substrate, not the engine.** A remote or
  already-running container carries its own isolation (or none). The engine
  does not enforce it. This is a known loss point.
- **The connection and message contracts remain separate decisions.**
  [ADR 0003](./0003-websocket-jsonl-middleware-connections.md) proposes
  WebSocket/JSONL connections to running middleware, and
  [ADR 0004](./0004-streaming-jsonl-middleware-protocol.md) proposes the
  request/response event protocol carried over them. Both remain Proposed;
  this ADR decides lifecycle and reachability, not their wire semantics.
- **Export/import stays cheap**: a compose file is self-describing, so a
  system definition that references one is fully portable to a machine with
  Docker.

## Alternatives considered

- **Pick a single substrate for V1 (Docker, compose, Wasm, or HTTP) and
  build only that.** Cheapest per-substrate to *start*, but it hardwires the
  engine's mental model and schema to one way of running middleware, makes
  reuse of existing services harder, and forces a rework to add a second
  substrate later. Rejected: it trades a small start cost for a large
  later cost, and §3.2 already expects multiple substrates eventually.
- **Wasm/wasix as the V1 substrate.** Most lightweight to start, but an
  immature ecosystem for arbitrary middleware logic and the worst fit for
  "reuse existing services." Rejected for V1; viable later as another
  endpoint.

## Open items

Tracked in [../questions/](../questions/README.md):

- [0001](../questions/0001-v1-middleware-substrate.md) — the substrate
  question this ADR answers. It is an architecture question (choosing a
  path, not demonstrating one), so it closes when this ADR is accepted;
  expressing the endpoint in the TOML schema is tracked separately under
  0013.
- [0002](../questions/0002-middleware-contract-wire-format.md) — acceptance
  of the separate connection and message proposals in ADRs 0003 and 0004.
  This ADR does not assume an HTTP-only contract or decide their semantics.
- [0013](../questions/0013-toml-schema-completeness.md) — the TOML schema;
  must express the lifecycle declaration (URL-to-compose vs. container +
  port), per-middleware config, and which service in a compose stack is the
  endpoint. ADR 0003's WebSocket path and other connection settings are
  tracked under the same question.
