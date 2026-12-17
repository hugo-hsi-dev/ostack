# Boundary Discipline

Apply when wiring validation, error handling, or framework adapters.

Validate, narrow types, and handle errors where data crosses a system boundary: CLI args, config files, external APIs, the network. Inside, trust the types. No re-validation and no defensive nil checks deep in call chains. Parse raw data into domain types at the boundary, and keep transport, storage, and framework types out of the public surface. Business logic lives in pure functions with no framework dependencies; the shell that calls them is thin.

Two tests. Is this data crossing a boundary right now? If not, the check is redundant. Can this be a pure function the shell just calls? If yes, extract it.
