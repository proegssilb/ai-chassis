# Summary
ADR 0001 sketches `system` as a block list (so it can carry provenance — e.g. middleware-injected system text). Every current vendor takes a string or a single message. Block-list `system` adds IR complexity for a capability no V1 backend consumes.

# Close When
The shape of `system` in the IR is finalized (block list vs. string), the adapter mappings for both Anthropic and OpenAI are specified, and the choice is consistent with the provenance question (0011).

# Details
A block-list `system` is symmetric with `messages[].blocks`, lets middleware inject system text with provenance (e.g. a persona middleware prepending a user-profile summary), and keeps the IR shape uniform. A string `system` matches every current vendor (Anthropic's top-level `system` string, OpenAI's `role:"system"` message), so the adapter is a trivial pass-through — but then provenance on system text has nowhere to live, and middleware that wants to inject system context must append to a string, which downstream middleware cannot attribute or strip cleanly.

# Conversations
- **2026-11-25** — ADR 0001 open items list: "Whether `system` is blocks or a string in the final schema." The provenance argument in favor of blocks came from the same discussion.
