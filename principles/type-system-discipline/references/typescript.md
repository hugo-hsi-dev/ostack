# Type-system discipline in TypeScript

Follow the repository's existing conventions, strictness settings, and schema library. Strengthen a type only where it removes a real ambiguity or unsafe use.

- Prefer narrowing and `satisfies` over `as`. An assertion validates nothing; isolate unavoidable ones and name the invariant that justifies them.
- A type guard must check everything its predicate promises.
- Add a `never` exhaustiveness check where a new variant must force every caller to handle it.
- Treat external input as `unknown` and parse it with the schema library the repo already uses, deriving the type from the schema (`z.infer`, not a parallel interface). Do not add a dependency for one simple guard.
- Keep `T[]` for total operations. Use a non-empty tuple only when callers need a guaranteed first element; return `T | undefined` when emptiness is legitimate.
- A plain `number` still admits negatives and `NaN`. Validate constraints the type cannot express where the value enters, and brand the result only if the distinction must travel across interfaces.
