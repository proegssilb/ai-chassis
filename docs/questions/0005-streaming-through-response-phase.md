# Summary
A response-phase pass that runs once on the full response is simple but kills token-by-token streaming to the client. A per-chunk pass preserves streaming but means middleware reasons about a partial, mutable response. A third option (a stream of IR block events) ties this to the IR design in ADR 0001.

# Close When
The streaming model is chosen and specified in the middleware contract (0002): what the response phase sees (full response, chunk, or IR event stream), what it may mutate, and how the engine reassembles the client-facing response.

# Details
Two base candidates from DESIGN.md §3.3: (a) run the response phase once on the full response — simple, uniform, but no token streaming; (b) run it per-chunk — streaming friendly, but middleware sees a partial response and must reason about incrementally-arriving blocks. A third option raised in discussion: the response phase operates on a stream of IR block events (ADR 0001), which it can filter/annotate and pass downstream — streaming-friendly and shape-stable, but pushes IR knowledge into middleware. The choice interacts with tool-call loop visibility: does the client see intermediate turns at all, or only the final answer once the loop resolves (0007)?

# Conversations
- **2026-11-25** — DESIGN.md §3.3 lists this as a direct consequence of the two-pass contract. The IR-event-stream option was added during the ADR 0001 discussion (2026-11-25) as a way to keep middleware shape-stable while preserving streaming.
