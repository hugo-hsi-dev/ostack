---
name: maintenance
description: "Update dependencies, change configuration, build or CI tooling, clean up the repository, or add a lint or check that stops a recurring mistake. Use for upgrades, version bumps, migrations to a new library version, config edits, and housekeeping."
---

# Maintenance

Do the update as you normally would. This skill changes these defaults:

- **Trust the installed version, not memory.** Read the lockfile or installed package, then the target version's own migration notes and changelog. Do not apply API knowledge from another version.
- **Let the package manager write lockfiles.** Update manifest and lockfile together through the tool; never hand-edit a lockfile.
- **Stay in scope.** No unrelated upgrades, reformatting, or publishing unless asked. Delete files the change made obsolete.
- **Enforce, don't document.** To stop a recurring mistake, add a type, lint, or test, show it fails on a real violation with [negative control](${CLAUDE_PLUGIN_ROOT}/playbooks/negative-control/PLAYBOOK.md), and delete any prose it replaces.
- **Verify the consumers.** Run the build, tests, and the integrations the change touches, not just the install.

Report the update, compatibility consequences, checks run, and anything blocked.

## Principles

Read a principle only when its situation comes up.

| Situation | Read |
| --- | --- |
| The change affects consumers of an API, config, or stored data | [Preserve contracts](${CLAUDE_PLUGIN_ROOT}/principles/preserve-contracts/PRINCIPLE.md) |
| External input validation or adapter placement needs choosing | [Boundary discipline](${CLAUDE_PLUGIN_ROOT}/principles/boundary-discipline/PRINCIPLE.md) |
| Setup or operations can be retried or interrupted | [Make operations idempotent](${CLAUDE_PLUGIN_ROOT}/principles/make-operations-idempotent/PRINCIPLE.md) |
| A recurring mistake needs prevention | [Encode lessons in structure](${CLAUDE_PLUGIN_ROOT}/principles/encode-lessons-in-structure/PRINCIPLE.md) |
| Obsolete paths remain beside the new one | [Subtract before you add](${CLAUDE_PLUGIN_ROOT}/principles/subtract-before-you-add/PRINCIPLE.md) |
| The edit spans many files or the check is worth rerunning | [Build the lever](${CLAUDE_PLUGIN_ROOT}/principles/build-the-lever/PRINCIPLE.md) |
| A migration spans many units | [Sequence verifiable units](${CLAUDE_PLUGIN_ROOT}/principles/sequence-verifiable-units/PRINCIPLE.md) |
| Only indirect evidence supports the result | [Prove it works](${CLAUDE_PLUGIN_ROOT}/principles/prove-it-works/PRINCIPLE.md) |
