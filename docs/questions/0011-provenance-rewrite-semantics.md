# Summary
If middleware B rewrites or drops a block whose provenance names middleware A, what happens to the provenance — inherited, replaced, or merged? No rule is chosen.

# Close When
A provenance lifecycle rule is specified in ADR 0001 (or a follow-up): what happens on rewrite, on drop, on merge, on passthrough, and how the final context window reports its provenance to the client (if at all).

# Details
Provenance exists so downstream middleware can attribute, filter, or strip injected context, and so the final context window can answer "who put this text in here?" (audit). But middleware routinely transforms upstream output: a summarization middleware rewrites RAG blocks, a formatting middleware restructures text, a filter middleware drops blocks it considers out-of-scope. Each operation must have a defined effect on the provenance of the blocks it touches. Candidate semantics: inheritance (the derived block carries the original provenance plus the transformer), replacement (the transformer's identity replaces the original), merge (both are listed), drop (dropped blocks take their provenance with them). The choice interacts with 0010 (system provenance) and 0012 (client visibility).

# Conversations
- **2026-11-25** — ADR 0001 open items list: "How `provenance` interacts with a middleware that rewrites or drops blocks it did not produce." The audit motivation was raised during the same discussion.
