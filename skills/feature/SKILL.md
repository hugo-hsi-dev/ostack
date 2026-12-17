---
name: feature
description: "Load before designing or building new behavior: a feature, page, endpoint, integration, command, or UI, including plans and design-only briefs, even mid-task and alongside project skills. Settles open product choices first, then builds and proves it."
---

# Feature

Build it as you normally would. This skill changes these defaults:

- **Settle product choices before code.** List the open ones (route or URL shape, who sees what, what's in scope) and ask, or state your pick.
- **Shape from the caller.** When the interface is not settled, sketch real call sites before internals. A design-only request ends with the recommendation and how to check it.
- **Integrate, don't bolt on.** Fit the requirement in as if it had been there from the start, not as another flag or branch beside the old path.
- **No compatibility layers for internal code.** Migrate every caller and delete the old path in the same change. Keep compatibility only for consumers outside the repo's control.
- **Subtract first.** Remove dead or redundant code in the area before adding structure.
- **Prototype when feel decides.** For a novel UI or architecture with no precedent in the codebase, use [prototype](<${CLAUDE_PLUGIN_ROOT}/playbooks/prototype/PLAYBOOK.md>) before committing to production code.
- **Verify on the real surface.** Run the acceptance conditions through the existing harness. If the repo has a verify-* skill (in `.claude/skills/` or `.agents/skills/`), drive the affected journeys with [live run](<${CLAUDE_PLUGIN_ROOT}/playbooks/live-run/PLAYBOOK.md>) before opening the PR. Use [compare artifacts](<${CLAUDE_PLUGIN_ROOT}/playbooks/compare-artifacts/PLAYBOOK.md>) when the work must match a reference.

Report in plain words first: the delivered behavior, the design choices that matter, the evidence, and the gaps. End with `Live run: done | skipped (reason)` and `Method: ostack:feature`.

## Principles

Read a principle only when its situation comes up.

| Situation | Read |
| --- | --- |
| Product experience or scope needs a tradeoff | [Experience first](<${CLAUDE_PLUGIN_ROOT}/principles/experience-first/PRINCIPLE.md>) |
| A new requirement changes an existing design | [Redesign from first principles](<${CLAUDE_PLUGIN_ROOT}/principles/redesign-from-first-principles/PRINCIPLE.md>) |
| Caller usage, ownership, or the interface is unclear | [Design from caller usage](<${CLAUDE_PLUGIN_ROOT}/principles/design-from-usage/PRINCIPLE.md>) |
| State variants or the data's shape need choosing | [Model the domain](<${CLAUDE_PLUGIN_ROOT}/principles/model-the-domain/PRINCIPLE.md>) |
| Types, signatures, or external schemas need designing | [Type-system discipline](<${CLAUDE_PLUGIN_ROOT}/principles/type-system-discipline/PRINCIPLE.md>) |
| Validation or framework-adapter placement is unclear | [Boundary discipline](<${CLAUDE_PLUGIN_ROOT}/principles/boundary-discipline/PRINCIPLE.md>) |
| Concurrent actors can write the same state | [Separate shared state](<${CLAUDE_PLUGIN_ROOT}/principles/separate-before-serializing-shared-state/PRINCIPLE.md>) |
| Operations can be retried or interrupted | [Make operations idempotent](<${CLAUDE_PLUGIN_ROOT}/principles/make-operations-idempotent/PRINCIPLE.md>) |
| Layers or hidden state are getting hard to follow | [Minimize reader load](<${CLAUDE_PLUGIN_ROOT}/principles/minimize-reader-load/PRINCIPLE.md>) |
| Other code, stored data, or deployments consume the changed behavior | [Preserve contracts](<${CLAUDE_PLUGIN_ROOT}/principles/preserve-contracts/PRINCIPLE.md>) |
| You are about to add an abstraction, layer, or flag | [Subtract before you add](<${CLAUDE_PLUGIN_ROOT}/principles/subtract-before-you-add/PRINCIPLE.md>) |
| A rewrite has explicit migration phases | [Outcome-oriented execution](<${CLAUDE_PLUGIN_ROOT}/principles/outcome-oriented-execution/PRINCIPLE.md>) |
| Multi-step work needs ordering or commit boundaries | [Sequence verifiable units](<${CLAUDE_PLUGIN_ROOT}/principles/sequence-verifiable-units/PRINCIPLE.md>) |
| The work is many similar edits or a check worth rerunning | [Build the lever](<${CLAUDE_PLUGIN_ROOT}/principles/build-the-lever/PRINCIPLE.md>) |
| Acceptance-test assertions need choosing | [Test behavior](<${CLAUDE_PLUGIN_ROOT}/principles/test-behavior-not-implementation/PRINCIPLE.md>) |
| Only indirect evidence supports the result | [Prove it works](<${CLAUDE_PLUGIN_ROOT}/principles/prove-it-works/PRINCIPLE.md>) |
