# Summary
A middleware that does not participate in a given hook event (e.g. a RAG lookup with no response-phase logic) needs a way to signal that, rather than always implementing a passthrough. The mechanism is undecided.

# Close When
The non-participation signaling mechanism is chosen and part of the middleware contract (0002): e.g. an explicit no-op response, an omitted hook endpoint, or a capability declaration at registration.

# Details
The two-pass contract gives each middleware (up to) two hooks. A purely stateless middleware may only use the request phase. Without a non-participation signal, every middleware must implement both hooks and return a passthrough, which is boilerplate and obscures capability. Candidate mechanisms: (a) an explicit no-op/passthrough response; (b) the substrate reports which hooks are implemented (capability discovery); (c) registration-time declaration in the TOML system definition.

# Conversations
- **2026-11-25** — Tracked as an open question in DESIGN.md §7. No mechanism chosen; interaction with the substrate's process model (0001) and the contract wire format (0002) is unresolved.
