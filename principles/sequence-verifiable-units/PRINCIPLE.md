# Sequence Verifiable Units

Apply to multi-step work (sweeps, migrations, runs of similar edits) and to how you stack commits and PRs.

Order work as small units that each end in a state you can check, and do not advance until the current one is green. A break caught at its unit is cheap to localize; a break caught after a batch is buried.

- In a sweep or migration, each unit is a bracket: known-good state, one change, run the check, proceed. Run the per-unit check even when a tool did the edit.
- When you commit, order the commits as an argument a reviewer can replay: the failing test, then the fix. The subtraction, then the reshape. The baseline, then the treatment. Shared scaffolding first. Each commit stands on its own.
