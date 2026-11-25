# Summary
When a middleware's response phase triggers a new request loop (e.g. MCP tool orchestration detects a tool call), the loop must re-enter the stack. Heavy recursion re-enters at the top (every layer sees every pass); light recursion re-enters at/below the triggering layer (cheaper, weaker guarantee). Neither is picked.

# Close When
Heavy vs. light recursion is chosen, the engine's re-entry tracking (light case) is specified, and the choice is reflected in the middleware contract (0002) and, if relevant, the TOML schema (0013).

# Details
The single round trip of §3.3 is not enough for agentic behavior: a tool call needs the tool to run, its result to go back to the model, and the model to take another turn before anything returns to the client. So the invocation contract must support recursion triggerable from the response phase, mid-unwind, without a new inbound client request (DESIGN.md §3.5).

- **Heavy**: re-enter at the top of the stack, exactly like a fresh top-level request. Uniform guarantee — every layer sees the full current state every pass. Cost: already-done work (memory lookup, RAG retrieval) re-runs on every tool-call round trip.
- **Light**: re-enter only at (or below) the layer that triggered it. Cheaper, but the engine must track *where* in the stack each loop re-enters, and outer middleware that never sees intermediate loops must trust that skipping them was fine.

# Conversations
- **2026-11-25** — DESIGN.md §3.5 introduces the trade-off with a diagram of both re-entry modes; neither option is picked. The section explicitly notes this sharpens the correlation (0003), streaming (0005), and termination (0008) questions.
