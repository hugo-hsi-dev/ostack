# Prove It Works

Apply after completing a task, before declaring done.

Check the real thing directly: run the feature, read the actual value, inspect the diff. Proxies do not count: file mtimes, cached output, a subagent's self-report, "it compiles", or a test you never saw fail. When a check fails, suspect the observation method before the system.

Script the check when you can. A deterministic script that reruns the comparison beats a one-time look. Keep its output where the user can see it, and commit it only when the trail must be auditable later.
