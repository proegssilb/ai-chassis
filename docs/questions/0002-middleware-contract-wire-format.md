# Summary
The middleware invocation contract's wire-level shape is unsettled: one HTTP-uniform interface for every substrate, or a transport-independent schema with per-substrate adapters? The two-pass onion shape itself is settled (DESIGN.md §3.3); only the substrate-level encoding remains open.

# Close When
The substrate-level shape of the contract (HTTP-uniform vs. schema + adapters) is decided, and the decision is reflected in the middleware interface and (if relevant) the substrate choice in 0001.

# Details
Middleware run as separate external processes (0001) need a contract the engine and each substrate can carry. Two candidates: (a) one HTTP-uniform interface for every substrate — simplest to reason about, but forces the HTTP mental model onto Wasm/Docker; (b) a transport-independent schema with per-substrate adapters — preserves substrate freedom but multiplies the adapter surface. The contract must express, at minimum: a request phase, a response phase, and correlation between the two.

Under the connection-oriented substrate ([ADR 0002](../adrs/0002-connection-oriented-middleware-substrate.md), Accepted), the engine reaches every middleware as a connection endpoint, so the wire format is whatever that endpoint speaks. V1 will almost certainly use HTTP, but the engine must not assume the contract is HTTP-only; this question is now the binding constraint on how much substrate freedom survives.

# Conversations
- **2026-11-25** — Raised as the biggest open item in DESIGN.md §3.3: the two-pass shape is settled, the wire-level details are not; the choice interacts with the substrate decision in 0001 because it "determines how much freedom exists on the substrate question later."
