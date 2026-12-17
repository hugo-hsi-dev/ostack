---
name: technical-writing
description: "Write, restructure, or edit technical documentation such as READMEs, guides, API references, design docs, changelogs, commit messages, and PR descriptions. Use when the output is prose for readers rather than code."
---

# Technical writing

Write so a tired engineer understands on the first read. If the user has a personal writing-style skill, it wins where the two disagree.

## Ground it

- Check every command, path, flag, example, link, and count against the source, and run examples where you can. Name what you could not check.
- Use the real symbol, file, or command name, not a description of it. Call each thing by one name throughout.
- One document, one mode: a tutorial (learn by doing), a how-to (steps to a goal), a reference (dry facts for lookup), or an explanation (why, with tradeoffs). Split and link instead of mixing.
- A PR description is a briefing a reviewer reads in under a minute: the problem, the resulting behavior, and what a reviewer needs to judge it. Link logs and long tables instead of pasting them.

## Cut the tells

These are the patterns readers now recognize as machine-written. Remove them.

- Vocabulary: additionally, crucial, delve, enhance, foster, landscape, pivotal, robust, seamless, showcase, testament, underscore, leverage, utilize. Use the plain word.
- Abstract metaphor nouns where a concrete word exists: surface, substrate, primitive, harness, vector, north star, flywheel.
- "Serves as", "stands as", "boasts" instead of "is" or "has". "Not just X, but Y". "From X to Y" when X and Y are not on a scale.
- Trailing "-ing" clauses that add no fact ("…, ensuring reliability"). Ideas forced into threes.
- Hedges stacked on hedges, filler ("it is important to note that", "in order to"), and generic closing summaries. State the plan or the fact.
- Em dashes as connectors, and a colon joining two clauses mid-sentence. Use a period.
- Bold on every term, bold labels that restate their line, decorative emoji, Title Case Headings. Use sentence case.
- Chatbot framing in a document: praise openers, "I hope this helps", "Let me know if".

## Sentences

- One idea per sentence. Split the sentence a reader has to reread; keep a long sentence that carries one thought.
- Say who does what. Instructions are commands, with the condition before the step.
- Be specific: not "schema changes can cause issues" but "a column rename fails the build".
- Make every "it", "this", and "they" point at one obvious thing.

## Principles

Read a principle only when its situation comes up.

| Situation | Read |
| --- | --- |
| Executable examples or claims about artifacts need evidence | [Prove it works](${CLAUDE_PLUGIN_ROOT}/principles/prove-it-works/PRINCIPLE.md) |
