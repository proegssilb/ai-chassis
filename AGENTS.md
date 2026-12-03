# Agent rules

## Design conversations → ADRs

When a design discussion (architecture, API shape, formats, contracts —
anything that will outlive the conversation) reaches a conclusion or a
well-formed proposal, capture it as a **short ADR** in `docs/adrs/`
(numbered, status `Proposed` until the user explicitly accepts it):

- **Include** every long-term-relevant aspect of the discussion: the
  decision, its rationale, the alternatives considered/rejected, and
  the constraints or loss points the decision creates.
- **Exclude** every short-term-only aspect: conversational scaffolding,
  examples that existed only to make a point, superseded intermediate
  positions, and process chatter.
- Keep it short: decision + rationale + consequences, not a narrative.
- Register it in `docs/adrs/README.md`.

## Unanswered design questions → `docs/questions/`

When a design question is discussed but **not fully answered**, record
it as a **numbered file in `docs/questions/`** (next free number,
kebab-case name) instead of leaving it in chat. Structure, per file:

- **`# Summary`** — what the question is and why it matters.
- **`# Close When`** — the criterion for resolving it (what evidence or
  decision would close it). Fill it in; leave explicit if genuinely
  unstated.
- **`# Details`** — the current state of the field around the question:
  options, trade-offs, constraints, prior decisions it depends on.
  **Not append-only** — rewrite it when the state of the field changes,
  so any agent can pick up the current state at any time.
- **`# Conversations`** — **append-only** history of the discussions
  that argued the question. One dated (`ISO YYYY-MM-DD`) summary per
  discussion: the strongest reasoning on each side, not a transcript.
  Later conversations append a new dated entry; never overwrite or edit
  an earlier one.

While a question remains open, **`# Summary` and `# Close When` are stable**.
Do not rewrite them to follow evolving proposals or discussion; record that
evolution in `# Details`. If architectural evolution makes the question
entirely irrelevant, close it unanswered with a clear justification instead of
repurposing it.

Register the new file in `docs/questions/README.md` (status `open`).
When a question is resolved, mark it `resolved` in the index, fill in
`# Close When` with what actually closed it, and link the ADR or design
section that resolved it.
