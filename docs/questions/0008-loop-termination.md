# Summary
How does a middleware-triggered loop stop? Candidate mechanisms — max iterations, a timeout, a middleware declining to loop again, or some combination — are all plausible and none is chosen.

# Close When
A termination policy is defined: what triggers loop stop (iteration cap, timeout, middleware refusal, combination), where the limits are set (per-stack in TOML vs. per-middleware), and how the engine reports a terminated-but-unresolved turn to the client.

# Details
Nothing in the current design decides how a loop stops. Candidate mechanisms: a global max-iterations cap, a wall-clock timeout, a middleware's response phase declining to trigger another loop (e.g. the MCP orchestrator deciding the model's repeated tool-call pattern is unproductive), or some combination. Likely needs to be expressible per-stack in the TOML system definition (0013), since different stacks have different risk profiles. Interaction with 0005: if the client only sees the final answer, a terminated loop's partial progress is silently lost; if it sees intermediate turns, termination is visible as an incomplete turn.

# Conversations
- **2026-11-25** — Listed as an open consequence in DESIGN.md §3.5: "max iterations, a timeout, or a middleware itself declining to loop again are all plausible and none is chosen." Repeated in DESIGN.md §7.
