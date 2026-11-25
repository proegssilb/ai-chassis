# Summary
The ADR 0001 IR assumes a set of block types (`text`, `tool_call`, `image`, `thinking`, …). Which of those are first-class in V1 — in particular whether `thinking` is included — is undecided.

# Close When
The V1 block type inventory is finalized in the IR spec (ADR 0001) and every type has a defined adapter mapping (or explicit "unsupported on this backend" behavior) for each V1 backend.

# Details
ADR 0001 holds that the IR must be the LCM of the vendor formats: any concept a V1 backend can emit or accept must have a home in the IR, or it is lost in translation the moment a request is routed to a backend that lacks it. That pulls `thinking` (Anthropic) and `tool_call`/JSON-string `arguments` (OpenAI) into the IR. The counter-argument is that the V1 backend target (Ollama, DESIGN.md §4) needs neither, so `thinking` could land when a backend supports it. The inventory also affects middleware: a `thinking` block is a first-class citizen middleware can filter or drop, which changes what "uniform shape" means in ADR 0001.

# Conversations
- **2026-11-25** — Raised during the ADR 0001 discussion: `thinking` should be first-class because Anthropic exposes it and the IR is the LCM of vendor formats; countered by "no V1 backend needs it, so defer." Open items list in ADR 0001 repeats it.
