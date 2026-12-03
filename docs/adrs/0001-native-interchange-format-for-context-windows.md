# ADR 0001 — Request/response schema for context windows

**Status:** Proposed

## Context

ai-chassis forwards every request to an inference backend (Ollama, vLLM,
hosted providers). The natural shortcut is to pick one vendor's request
schema as the engine's internal format and write one small adapter for the
rest. That fails for two reasons:

1. **The engine's context window is not a vendor's context window.**
   Middleware (§3.2 of DESIGN.md) needs to see per-block provenance
   ("which RAG document / memory hit produced this text"),
   and the engine must carry turn identity across the
   request/response loops of tool calling (§3.5). No vendor schema
   expresses either.
2. **Vendor schemas are asymmetric.** Anthropic's is block-based and
   carries first-class tool-use blocks; OpenAI's is message-based and
   serializes tool arguments as JSON strings. Whichever one is chosen
   as native, the other's adapter degrades the richer side, and
   middleware written against the native format inherits the
   asymmetry.

Adopting a vendor format also makes the engine's client API (§4 V1
scope) an accidental copy of that vendor's API — a constraint on every
future middleware author, for no benefit the engine needs.

## Decision (proposed)

The engine defines its own JSON **request/response schema (IR)** for a
context window and passes requests and responses in that schema to a
per-backend adapter. The IR is defined as the *least* superset of the
vendor schemas: every concept either vendor expresses has a home in the
IR, and the IR adds the concepts the engine itself needs. It does not add
concepts beyond that.

Core shape:

- Content is a list of typed **blocks** (`text`, `tool_call`,
  `image`, `thinking`, …), not a single string.
- **Tools** use a vendor-neutral function shape: `name`,
  `description`, `parameters` (JSON Schema), with arguments always a
  **parsed object** — middleware never round-trips JSON strings.
- A first-class **`tool` role** for tool results, so neither vendor's
  workaround (Anthropic's `tool_result` inside a user message,
  OpenAI's pseudo `role:"tool"` message) leaks into middleware code.
- Every request and response envelope carries four identity fields:
  - **`user_id`** identifies the user on whose behalf the request runs.
  - **`conversation_id`** identifies the conversation across turns.
  - **`turn_id`** identifies one logical turn, including any tool-call
    loops of §3.5.
  - **`step`** is the one-based step number within that turn. A request
    and its corresponding response have the same `turn_id` and `step`;
    each middleware-triggered loop increments `step`.

  Ownership of user and conversation identity, and the conversation
  lifecycle, remain open under 0015.
- **`provenance`** on blocks: `{ middleware, source }`, so downstream
  middleware can attribute, filter, or strip injected context. It is
  **stamped by the engine, never written by middleware** — the engine
  sees at each stack position who emitted and touched each block
  (lifecycle rule open: 0011).
- A unified **`stop_reason`** enum: `end_turn`, `tool_call`,
  `max_tokens`, `stop_sequence`, `filtered`.

Illustrative request:

```json
{
  "user_id": "user-42",
  "conversation_id": "conversation-abc",
  "turn_id": "turn-abc123",
  "step": 1,
  "model": "llama3.1:8b",
  "sampling": { "temperature": 0.7, "max_tokens": 1024 },
  "system": [ { "type": "text", "text": "You are a helpful assistant." } ],
  "tools": [
    {
      "name": "get_weather",
      "description": "Get current weather for a city",
      "parameters": {
        "type": "object",
        "properties": { "city": { "type": "string" } },
        "required": ["city"]
      }
    }
  ],
  "messages": [
    { "role": "user",
      "blocks": [ { "type": "text", "text": "What's the weather in Paris?" } ] }
  ]
}
```

Illustrative tool-call response:

```json
{
  "user_id": "user-42",
  "conversation_id": "conversation-abc",
  "turn_id": "turn-abc123",
  "step": 1,
  "blocks": [
    { "type": "tool_call", "id": "call-xyz789",
      "name": "get_weather", "arguments": { "city": "Paris" } }
  ],
  "stop_reason": "tool_call",
  "usage": { "input_tokens": 25, "output_tokens": 5 }
}
```

## Consequences

- The engine owns a **request/response schema**, not a middleware
  transport or invocation protocol. [ADR 0003](./0003-websocket-jsonl-middleware-connections.md)
  proposes how the engine connects to middleware, and
  [ADR 0004](./0004-streaming-jsonl-middleware-protocol.md) proposes how
  it streams IR request/response data over that connection.
- The IR is the candidate client API surface (§4), but whether clients
  see it as-is or through a projection that hides engine-internal fields
  remains open under 0012. This ADR defines the schema, not its public
  exposure.
- Each backend gets a **bidirectional adapter** (IR→vendor on the way
  out, vendor→IR on the way back). Translating the example above:
  - Anthropic: `system[]` → top-level `system` string; `tool_call`
    block → `tool_use` block with `input` (already an object);
    `role:"tool"` → `tool_result` inside a user message;
    `stop_reason` `tool_call`→`tool_use`, `end_turn`→`end_turn`.
  - OpenAI: `system[]` → `role:"system"` message; `tool_call` block →
    `message.tool_calls` with `arguments` **serialized to a JSON
    string**; `role:"tool"` → `role:"tool"` message (maps 1:1);
    `stop_reason` `tool_call`→`tool_calls`, `end_turn`→`stop`,
    `max_tokens`→`length`.
- **Lossy in both directions, at known points.** `provenance`,
  `user_id`, `conversation_id`, `turn_id`, and `step` are dropped at
  backend boundaries; they identify engine and product context, not
  vendor context. `stop_reason:"filtered"` has no Anthropic
  equivalent and maps lossily to `end_turn`. Anthropic `thinking`
  blocks have no OpenAI equivalent (or map to the newer `reasoning`
  field) — the adapter decides per backend. The IR must remain the LCM
  of the vendor formats plus the engine's own concepts; anything the
  IR cannot express is lost the moment a request is routed to a
  backend that lacks it.
- Middleware sees a **uniform shape** regardless of backend: parsed
  tool arguments, a dedicated tool role, and provenance — no
  vendor-specific branches in middleware code.

## Alternatives considered

- **Adopt one vendor format as native.** Cheapest to build, but the
  engine's context window is permanently shaped like one provider's,
  its client API is an accidental copy of a third party's, and the
  engine-internal concepts (provenance, turn identity) have nowhere
  to live. Rejected on principle: the similarity of the two vendor
  formats is evidence they converge on the *client* problem, not
  evidence the *engine* problem should look like them.
- **Per-middleware adapters (no shared IR).** Pushes the asymmetry
  into every middleware implementation; each middleware re-solves
  tool-call parsing and vendor branching. Rejected.

## Open items

Tracked in [../questions/](../questions/README.md):

- [0009](../questions/0009-ir-block-type-inventory.md) — exact block
  type inventory (is `thinking` first-class from V1, or added when a
  backend supports it?).
- [0010](../questions/0010-ir-system-shape.md) — whether `system` is
  blocks or a string in the final schema.
- [0011](../questions/0011-provenance-rewrite-semantics.md) — how
  `provenance` interacts with a middleware that rewrites or drops
  blocks it did not produce.
- [0005](../questions/0005-streaming-through-response-phase.md) —
  response-stream reassembly and client visibility still open under the
  protocol proposed by ADR 0004.
- [0012](../questions/0012-public-api-surface.md) — client API
  surface: the IR envelope as-is, or a thinner public wrapper hiding
  engine-internal fields from end clients.
- [0015](../questions/0015-responsibility-inventory.md) — ownership
  and lifecycle of `user_id` and `conversation_id`, and which layer
  assigns or validates them.
