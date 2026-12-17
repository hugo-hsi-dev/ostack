# Subtract Before You Add

Apply when sequencing an addition, refactor, or rewrite, judging diff size, or tempted to add an abstraction, layer, or threaded flag.

Remove complexity first, then build. Leave the design simpler and more capable behind the same or a smaller surface than you found it.

- Delete dead code, one-caller wrappers, and redundant checks in the area before adding structure.
- Make the smallest change that solves the problem. Fewer lines beat elegant boilerplate.
- No speculative validators, parsers, options, or guards beyond what the requirement demands.
- Put a repeated choice behind one source of truth and pass the result down.
- A reference with no novel content gets deleted, not left as a stub.
