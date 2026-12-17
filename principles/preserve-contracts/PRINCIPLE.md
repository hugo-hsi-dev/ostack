# Preserve Supported Contracts

Apply when changing behavior consumed outside the edited code: public APIs, persisted data, wire formats, CLI output, configuration, or independently deployed clients.

Decide who consumes the contract before judging the change safe.

- **Internal APIs with controlled callers migrate together.** Move every caller and delete the old API in the same change. No compatibility layer, no parallel old-and-new paths. Rewrite tests to the new contract and delete tests that only pinned the old internals.
- **External consumers and independent deployments** get the compatibility or staged migration the project promises. Consider old readers with new data, new readers with old data, and half-finished migrations.
- Trace consumers past symbol references: serialized field names, schemas, other languages, scripts, flags, scheduled jobs.
- Check the installed dependency version and its migration notes, not your memory of another version.
- A search with no matches covers only what was searched. Name the consumers you could not rule out.
