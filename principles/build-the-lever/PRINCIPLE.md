# Build the Lever

Apply to any non-trivial work, not just bulk work: edits, migrations, analyses, checks.

Build the tool that does or proves the work (a codemod, script, generator, or rerunnable check) instead of doing it by hand. Hand-done changes can only be re-verified by redoing them. The bar is triviality, not repetition: skip the tool only for a couple of obvious edits.

- Do the first unit by hand, then build the tool and prove it by rerunning it on that unit. Make it safe to rerun.
- A deterministic tool beats fan-out. When you do fan out to subagents, write the recipe, the verification contract, and the do-not-touch fences in one file the delegates read and cannot edit.
- Applying this produces a file. No script, codemod, generator, or delegate brief in the diff means you didn't apply it. Keep it in the repo when the work outlives the session.
- Build the smallest script that does or proves the job, never a framework.
