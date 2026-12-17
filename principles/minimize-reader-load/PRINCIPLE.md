# Minimize Reader Load

Apply when reviewing or shaping code that's hard to trace.

Reader load has two independent axes: layers to trace between the question and the answer, and hidden or mutable state to hold in your head. Guard both.

- Collapse layers that only forward: wrappers with one caller, adapters with no second implementation, pass-through methods. Inline them. A new layer must hide a real decision.
- Shrink state scope: returns over mutations, locals over fields, fields over module state, module state over globals. Derive instead of sync.
- Name an invariant once at the boundary, not in every consumer.

The test: can a new reader answer "where does X come from?" and "what can change X?" in under 30 seconds? If not, cut layers or cut state.
