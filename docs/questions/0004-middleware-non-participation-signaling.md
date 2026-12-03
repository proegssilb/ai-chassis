# Summary
A middleware that does not participate in a given hook event (e.g. a RAG lookup with no response-phase logic) needs a way to signal that, rather than always implementing a passthrough. The mechanism is undecided.

# Close When
The non-participation signaling mechanism is chosen and part of the middleware contract (0002): e.g. an explicit no-op response, an omitted hook endpoint, or a capability declaration at registration.

# Details
Under the streaming proposal there are no fixed HTTP hook endpoints to omit. The chassis opens a request or response document stream with `begin`; middleware can immediately return `pass /`, while silence means normal participation. This avoids implementing a content passthrough and permits participation to vary by document.

A registration-time declaration could still let the engine avoid opening a response stream that a middleware will never use, and could make system capabilities visible before a turn starts. Whether that optimization and introspection are required remains open and interacts with 0013.

# Conversations
- **2026-11-25** — Tracked as an open question in DESIGN.md §7. No mechanism chosen; interaction with the substrate's process model (0001) and the contract wire format (0002) is unresolved.
- **2026-12-02** — ADR 0004 proposed `pass /` as the runtime non-participation signal. Retained the narrower open question of whether static participation declarations are also needed.
