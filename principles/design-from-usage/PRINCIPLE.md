# Design from Caller Usage

Apply when choosing or reviewing representations, ownership, or interfaces whose caller usage is not yet clear.

Judge a design by how directly real callers express their intent and how much implementation knowledge they must carry, not by how orderly the internals look.

- Sketch the signatures together with two or three real call sites before writing internals. Ground them in actual callers, types, and tests, and keep assumptions marked as assumptions.
- Repeated caller coordination, leaked representations, split ownership, and hand-synchronized lists mean responsibility sits in the wrong place. The [boundary symptoms](references/design-red-flags.md) give concrete cases.
- Compare alternatives only when an unresolved assumption could change the choice.

State the consequential tradeoff and how the chosen shape can be checked.
