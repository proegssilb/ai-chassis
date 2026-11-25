# Summary
A middleware's response-phase call must identify itself as the other half of its own earlier request-phase call, when the two are separate invocations of a separate external process. Minimum requirement: an invocation/turn ID threaded by the engine through both calls.

# Close When
The correlation mechanism is defined in the middleware contract (0002) — what ID(s) the engine threads, where they appear in the request/response, and what they mean under recursion (a turn may span several request/response pairs).

# Details
Middleware run as separate external processes cannot close over local state across the two passes (DESIGN.md §3.3). So a response-phase hook needs "which request-phase call of this same invocation is this the other half of." The minimum is an invocation ID the engine generates and threads through both calls. This matters more for substrates with no guaranteed process affinity (e.g. HTTP middleware behind a load balancer) than for a long-lived container that can hold state in memory. §3.5 recursion sharpens it: if loops re-enter the stack, the correlation key may have to mean "turn" rather than "single request/response pair."

# Conversations
- **2026-11-25** — Argued that an invocation/turn ID threaded by the engine is the minimum; noted it is the difference between in-process objects (close over local state) and separate external processes (no such affordance). Interaction with heavy-vs-light recursion flagged as unresolved.
