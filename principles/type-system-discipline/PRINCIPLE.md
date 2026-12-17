# Type System Discipline

Apply when designing types, reviewing a function signature, or writing code in any statically-typed language.

Make the compiler reject impossible states, mismatched primitives, and unhandled variants. Define errors and special cases out of existence before adding handlers for them.

- **Brand semantic primitives** when mixing them up would be a real bug: two arguments of one primitive type that mean different things get distinct types. Validate once at creation, trust downstream.
- **External data is untyped until parsed.** JSON, RPC payloads, CLI args, config, environment variables, and database rows go through a parse function at the boundary that returns the typed model.
- **Derive types from authoritative schemas.** When a schema file owns a shape, derive the type from it instead of hand-rolling a parallel one.

For TypeScript specifics, see [TypeScript](references/typescript.md).
