# ai-chassis — Design Spec

> **Status: pre-code.** Everything in this document is a proposal, not a
> description of an implementation. No engine, no middleware runtime, no
> config schema, no API exists yet. Names, shapes, and decisions below are
> starting points for iteration, not commitments — see [Philosophy](#philosophy).

## 1. Problem

The AI tooling ecosystem treats the LLM call as "the product." Everything
that actually makes an AI system useful — retrieval/RAG, tool orchestration
(MCP), plugin/extension management, memory — gets treated as peripheral
infrastructure bolted onto whichever layer happens to own the user-facing
surface. Today that's usually the chat UI (e.g. Open WebUI). This holds even
at single-user, hobbyist scale, not just in enterprise deployments.

Anyone who has used both a frontier AI product (Claude, ChatGPT, etc.) and a
self-hosted local LLM setup can see the fallacy here: frontier products are
obviously *not* just an LLM API with a chat window on top. They're a
coherent system — routing, memory, tool use, retrieval, and orchestration
logic all designed together. Self-hosted setups rarely have an equivalent,
because there's no reference architecture that treats "a complete AI
system" as a first-class thing to define.

Existing gateway products — Bifrost, Kong AI Gateway, Portkey, TrueFoundry —
solve a real but narrower problem: multi-provider routing, failover,
latency, observability, and governance across LLM calls and MCP tool
invocations. They operate *underneath* the system, not *as* the system. None
of them ask "what is the declarative shape of an entire AI product?" the way
a web framework asks "what is the declarative shape of a web app?" (routes +
auth + persistence + templating, understood as one coherent unit, not four
unrelated libraries a developer happens to wire together).

## 2. What ai-chassis is trying to be

ai-chassis is a **middleware engine that defines complete AI systems as a
single portable artifact**, not another LLM gateway and not an inference
runtime.

It does not run inference itself. An end-user application calls ai-chassis'
API instead of calling an LLM provider directly. ai-chassis runs that
request through a configurable pipeline of middleware (RAG, memory, tool
orchestration, etc.), then forwards the resulting, modified request to an
actual inference backend (Ollama, vLLM, or a third-party provider) and
returns the result.

The unit of value is not "a faster/cheaper LLM call." It's **the assembled
system**: which middleware runs, in what order, configured how, talking to
which backend. That assembly should be something you can name, version,
export, hand to someone else, and re-import — the same way a `docker-compose.yml`
or a web framework's route table is a portable description of a running
system, not just config for a single component.

### What it explicitly is not

- Not an inference server. It calls out to one (Ollama, vLLM, hosted APIs).
- Not primarily a multi-provider router/failover tool. Provider routing may
  fall naturally out of the backend-connection concept, but it's a
  secondary concern, not the reason this exists.
- Not a chat UI. It's the layer a chat UI (or any other client) would sit on
  top of.
- Not, at this stage, a claim about which execution substrate, config
  format details, or API shape are correct — those are open questions this
  doc frames but does not close.

## 3. Core concepts

### 3.1 System definition = the TOML config

The V1 deliverable is an engine that can **export and import an entire AI
system definition as a single TOML file.** The config file is not "settings
for the engine" — it defines the overall system structure, minus state and
secrets: which middleware are wired in, their order, their individual 
configuration, and which inference backend(s) the assembled pipeline calls.

This gives the project a concrete, testable definition of done for V1: take
a running system, make sure it can forward a conversation correctly, export
its config, hand the file to someone else (or another instance), import it,
and get the same system structure back — same middleware stack, same
behavior against the same set of example conversations (once state of stateful
middleware is accounted for).

### 3.2 Middleware are external processes, not library code

Individual capabilities — RAG, MCP tool orchestration, memory, future
capabilities not yet imagined — are **not** implemented as logic baked into
the engine's own codebase. Each one runs as a separate process that the
engine orchestrates. The engine's job is invocation and pipeline
composition, not implementing every capability itself.

Rationale: this is what makes "export a system as a config file" meaningful
rather than cosmetic. If capabilities were compiled-in engine code, the
config would just be feature flags. Because they're external processes, the
config is genuinely describing *which independently-developed pieces* make
up this system — closer to how a docker-compose file names images than how
a settings file names booleans.

In a slightly ironic choice, docker containers are the first supported way
of dealing with middleware. There are two high-level modes of operation: use
an already existing container, or spin up a docker-compose stack (possibly of
one container). This allows for ai-chassis to both manage middleware for you,
and for teams with enhanced security requirements to make sure their setups
are tuned properly.

[ADR 0002](docs/adrs/0002-connection-oriented-middleware-substrate.md) accepts
this as a connection-oriented substrate: the engine either manages a Compose
stack or connects to an existing container, but invocation is the same in both
cases. ADR 0003 separately proposes the WebSocket/JSONL connection protocol;
neither decision makes process or container identity a correlation key.

### 3.3 Invocation contract: two-pass, onion-shaped

Middleware isn't a one-way pipe from client to backend. It's **two passes
through the same ordered stack — an onion, not a conveyor belt.** A request
passes inward through each middleware layer on its way to the model; the
response passes back outward through the same layers, in reverse order, on
its way to the client. Each middleware participates in up to two logical
phases: request and response. These phases need not be separate network calls.

This allows stateful and stateless middleware equally well. A middleware that
needs state across the round trip — memory being the clearest case, but also
e.g. token-budget tracking, or an MCP tool call whose result needs to be woven
into the eventual response — stashes whatever it needs when it sees the request
on the way in, and picks it back up when that same invocation's response
passes back through on the way out. Purely stateless middleware (e.g. a RAG
lookup that only ever touches the request, never the response) simply doesn't
implement the response-phase hook, or implements it as a passthrough.

```mermaid
flowchart LR
    client[Client app]
    mw1[Middleware 1<br/>e.g. memory]
    mw2[Middleware 2<br/>e.g. RAG]
    mw3[Middleware 3<br/>e.g. MCP tools]
    backend[Inference backend]

    client -->|"1 request in"| mw1
    mw1 -->|"2 request in"| mw2
    mw2 -->|"3 request in"| mw3
    mw3 -->|"4 request in"| backend
    backend -->|"5 response out"| mw3
    mw3 -->|"6 response out"| mw2
    mw2 -->|"7 response out"| mw1
    mw1 -->|"8 response out"| client
```

Same three middleware, two passes: request phase runs 1→2→3 (client toward
backend), response phase runs the *same stack in reverse*, 3→2→1 (backend
back toward client) — mirrored order, the same guarantee every web
middleware framework makes.

The two-pass onion shape remains the architectural invariant. Its proposed
contract is split into three layers:

- **Request/response schema.** [ADR 0001](docs/adrs/0001-native-interchange-format-for-context-windows.md)
  proposes a vendor-neutral IR. Every request and response envelope carries
  `user_id`, `conversation_id`, `turn_id`, and `step`; matching phases share
  turn and step identity, while middleware-triggered loops increment `step`.
- **Middleware connections.** [ADR 0003](docs/adrs/0003-websocket-jsonl-middleware-connections.md)
  proposes persistent, bidirectional WebSocket connections carrying one
  complete JSONL record per WebSocket text message. Multiple streams can share a
  connection; protocol IDs, not connection identity, correlate their data.
- **Streaming protocol.** [ADR 0004](docs/adrs/0004-streaming-jsonl-middleware-protocol.md)
  proposes separate request and response IR document streams with `begin`
  identity metadata, per-record `stream_id`, `(op, path, value)` state
  synchronization, buffering, and commit frontiers.

These ADRs are **Proposed**, not accepted. The remaining contract questions
are tracked separately:

- **Contract acceptance** (0002): whether ADRs 0003 and 0004 become the V1
  connection and message contracts.
- **Correlation** (0003): exact guarantees linking request/response streams,
  `turn_id`/`step`, and protocol `stream_id` under recursion and interleaving.
- **Non-participation** (0004): whether per-document `pass /` is sufficient
  without static capability declarations.
- **Reassembly and visibility** (0005): how transformed streams gate each
  layer and whether clients see intermediate tool-loop responses.
- **Control flow** (0006–0008): stack shape, short-circuit behavior,
  heavy-versus-light recursion, and termination policy above the proposed
  buffer/flush/block mechanism.

### 3.4 Request flow (illustrative, not final)

The stack in §3.3's diagram is what the TOML file describes: an ordered
list of middleware reachable through connection-oriented endpoints.

```mermaid
flowchart TB
    mw1[Middleware 1] -.reachable as.-> endpoints
    mw2[Middleware 2] -.reachable as.-> endpoints
    mw3[Middleware 3] -.reachable as.-> endpoints

    subgraph endpoints[middleware endpoints]
        compose[Compose-managed stack]
        existing[Already-running container]
    end
```

Each middleware's lifecycle declaration, connection endpoint, config, and
position in the stack are what the TOML file records. ADR 0002 accepts the
two lifecycle/reachability modes; ADR 0003 proposes WebSocket/JSONL as their
common connection protocol. The stack shown is linear for simplicity;
whether the real model is strictly linear, a DAG, or allows
branching/short-circuiting remains open under 0006.

### 3.5 Recursion: how much of the stack re-runs?

§3.3 covers a single round trip: one request phase in, one response phase
out. That's not enough for agentic behavior. When MCP tool orchestration
middleware sees, on the response phase, that the model wants to call a
tool, "transform the response and keep unwinding" isn't the right move —
the tool needs to run, its result needs to go back to the model, and the
model needs another turn before anything is ready to return to the client.
That's the response phase deciding a new request phase has to happen,
mid-unwind, without a new inbound client request driving it.

So the invocation contract needs recursion triggerable from **both** sides:
the normal case (client → request phase → backend) and this case (a
middleware's response-phase hook → another request phase → backend again).
Web middleware frameworks don't usually need the second kind — an Express
or Koa response-phase handler doesn't get to say "hold on, re-invoke the
handler before you finish unwinding." Here, it has to.

Once a middleware can trigger that, there's a real cost/consistency
trade-off in how much of the stack re-runs:

- **Heavy recursion.** A triggered loop re-enters at the *top* of the
  stack, exactly like a fresh top-level request — layer 1 through the
  backend and back out again, every time. Every layer gets a simple,
  uniform guarantee: "whatever loop iteration this is, I see the full
  current state of the turn, handled the same way I'd handle any request."
  Costly if it means memory lookup or RAG retrieval — work that's already
  done for this logical turn — re-runs on every tool-call round trip.
- **Light recursion.** A triggered loop re-enters only at (or below) the
  layer that triggered it — outer layers that already did their job for
  this turn are skipped on the loop. Cheaper, but the engine now has to
  track *where* in the stack a given loop re-enters, and outer middleware
  that never sees the intermediate loops has to trust that skipping them
  was fine — a much weaker guarantee than "I always see every pass."

```mermaid
flowchart LR
    client[Client app]
    mw1[Middleware 1<br/>e.g. memory]
    mw2[Middleware 2<br/>e.g. RAG]
    mw3[Middleware 3<br/>e.g. MCP tools]
    backend[Inference backend]

    client --> mw1 --> mw2 --> mw3 --> backend
    backend -.tool call detected on response phase.-> mw3
    mw3 -.heavy: re-enter at layer 1.-> mw1
    mw3 -.light: re-enter at layer 3 only.-> mw3
```

Neither option is picked yet. This also isn't independent of the other
open items in §3.3 — it makes them sharper:

- **Correlation.** If light recursion means outer middleware only see part
  of a multi-loop turn, "which invocation is this the other half of"
  (§3.3) has to mean "which *turn*," not just "which single request/response
  pair" — a turn may now span several request/response pairs.
- **Streaming.** Does the client see intermediate tool-call turns at all,
  or only the final answer once the loop resolves (§3.3)?
- **Termination.** Nothing here yet decides how a loop stops — max
  iterations, a timeout, or a middleware itself declining to loop again are
  all plausible and none is chosen.

## 4. V1 scope

**In scope for V1:**

- A middleware engine process that can load a system definition from TOML
  and assemble the corresponding pipeline.
- Export of a running/loaded system's definition back out to TOML.
- The accepted connection-oriented substrate (ADR 0002): reach middleware
  through a Compose-managed stack or an already-running container so the
  pipeline concept is real, not theoretical.
- At least one inference backend connection (e.g. Ollama) so a request can
  flow end-to-end: client → engine → middleware → backend → client.
- An API surface client applications call instead of calling an LLM
  provider directly.

**Explicitly out of scope for V1** (may come later, not blocking the first
deliverable):

- Multi-provider routing/failover as a polished feature. Not useful for
  early prototypes, easy to implement in middleware.
- A plugin marketplace or ecosystem of pre-built middleware. Important, but
  needs the concept proven before it's worth building.
- Additional lifecycle or substrate mechanisms beyond ADR 0002. Easy enough
  to add later.
- A UI. V1 is API/config-level only. Important, doesn't prove the concept.

## 5. Philosophy

Favor fast iteration over up-front architectural certainty. It's unknown
whether this category of software provides any value at all. So prove the
cheapest version of the concept possible, measure its value, and if the
idea is worth iterating on, do so in ways that are cheap and high-value.

Practical implication: nothing in this document should be read as locked
in. Sections 3.3 and 4 in particular are expected to change once there's
code to react to. This document exists to give iteration a shared starting
point and shared vocabulary, not to prevent iteration from changing course.

## 6. Relationship to adjacent tools

LLM gateways (Bifrost, Kong AI Gateway, Portkey, TrueFoundry) and
ai-chassis solve different problems. Gateways answer "how do I route,
observe, and govern calls across multiple LLM providers and MCP tools."
ai-chassis is trying to answer a layer up: "what is the declarative,
portable shape of an AI system as a whole, of which an LLM call is one
part." A gateway could plausibly sit *underneath* an ai-chassis backend
connection as an implementation detail (e.g., the thing ai-chassis calls
when it forwards a request to "the inference backend" could itself be a
gateway doing provider routing). That composition is speculative, not
designed yet.

Harnesses for coding agents duplicate functionality, and this is acceptable;
the functionality and tools you setup in ai-chassis are expected to generalize
across different user-facing surfaces, while MCPs set up in a coding agent
probably do not generalize outside of coding.

Chat UIs may choose to be a minimal skin over ai-chassis, or may choose to
duplicate functionality from ai-chassis, or may choose to manage ai-chassis
itself. There are use cases for each path, and it is not the job of
ai-chassis to go out of its way to make any of those paths harder.

MCP gateways are great for the problems they do solve — routing and
observability across tool calls — but they're structurally half-blind:
they only ever see the tool call traffic, never the request that produced
it. That rules out things like Tool RAG (deciding which tools to even
expose to the model based on what's actually in the prompt), because the
prompt itself is invisible to an MCP gateway. An MCP-orchestration
middleware inside ai-chassis doesn't have that limitation — it sits inside
the two-pass stack (§3.3) and sees the full request on the way in, not
just whatever tool call falls out the other end.

## 7. Open questions (tracking)

> **Canonical tracker:** [docs/questions/](docs/questions/README.md) —
> one numbered file per question, with its current state and the dated
> history of the discussions that argued it. New questions go there
> first (see AGENTS.md).

- ~~[0001](docs/questions/0001-v1-middleware-substrate.md)~~ — *resolved*
  by [ADR 0002](docs/adrs/0002-connection-oriented-middleware-substrate.md):
  the engine is connection-oriented — reach a URL-to-compose file or an
  already-running container + port, rather than picking one substrate. (§3.2)
- **Proposed contract stack, not yet accepted:**
  - [ADR 0001](docs/adrs/0001-native-interchange-format-for-context-windows.md)
    defines the request/response schema and identity fields, not transport or
    public API exposure.
  - [ADR 0003](docs/adrs/0003-websocket-jsonl-middleware-connections.md)
    proposes persistent WebSocket/JSONL middleware connections.
  - [ADR 0004](docs/adrs/0004-streaming-jsonl-middleware-protocol.md)
    proposes request/response state-sync streams over those connections.
- **Contract and streaming:** [0002](docs/questions/0002-middleware-contract-wire-format.md)
  tracks acceptance of ADRs 0003/0004; [0003](docs/questions/0003-two-pass-correlation-id.md)
  tracks exact cross-phase stream identity; [0004](docs/questions/0004-middleware-non-participation-signaling.md)
  tracks static versus per-document non-participation; and
  [0005](docs/questions/0005-streaming-through-response-phase.md) tracks
  reassembly and client visibility of intermediate loops. (§3.3)
- **Pipeline shape and recursion:** [0006](docs/questions/0006-pipeline-shape-linear-vs-dag.md),
  [0007](docs/questions/0007-heavy-vs-light-recursion.md), and
  [0008](docs/questions/0008-loop-termination.md) decide stack shape,
  heavy/light re-entry, and termination above ADR 0004's mechanism. (§3.5)
- **IR and client API:** [0009](docs/questions/0009-ir-block-type-inventory.md),
  [0010](docs/questions/0010-ir-system-shape.md),
  [0011](docs/questions/0011-provenance-rewrite-semantics.md), and
  [0012](docs/questions/0012-public-api-surface.md) cover block types, system
  shape, provenance lifecycle, and public projection of the proposed schema.
- **System definition:** [0013](docs/questions/0013-toml-schema-completeness.md)
  covers the TOML needed to round-trip lifecycle, WebSocket endpoints,
  middleware configuration, and backend connections. (§3.1)
- **Backend capability:** [0014](docs/questions/0014-backend-capability-discovery.md)
  covers capability declaration and possible `begin` metadata.
- **Identity and responsibility:** [0015](docs/questions/0015-responsibility-inventory.md)
  covers ownership and lifecycle of the identity fields now present in ADR
  0001, plus memory, recall, retention, and consent.
- **Failure handling:** [0016](docs/questions/0016-middleware-failure-modes.md)
  covers malformed events, timeouts, disconnect/reconnect, retries, and
  partial-stream failure under ADRs 0003/0004.
