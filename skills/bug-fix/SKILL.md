---
name: bug-fix
description: "Load before fixing a bug, crash, error, failing or flaky test, broken build or deploy, or regression, even mid-task and alongside project skills. Reproduces it, finds the root cause, adds a failing regression check, and proves the fix."
---

# Bug fix

Reproduce, find the cause, fix, verify, as you normally would. This skill changes these defaults:

- **See the regression check fail first.** Run it on the unfixed code with [negative control](<${CLAUDE_PLUGIN_ROOT}/playbooks/negative-control/PLAYBOOK.md>). A test written alongside the fix and never seen red proves nothing. When a test is impractical, keep the reproduction as the before-and-after check.
- **Check for an earlier fix.** Look through commits and PRs for a previous fix of the same symptom before forming your own theory.
- **Fix where the fault starts.** A guard, retry, clamp, or caught error at the place the symptom showed is not a fix unless the state there is legitimate.
- **Ship only what the evidence supports.** Revert edits made for hypotheses you rejected, and drop belt-and-suspenders changes that "might help".
- **Fix the pattern.** Search for the same fault elsewhere before calling it done.
- **When you commit, order it as proof.** The failing test lands before the fix. This is about order, not a reason to commit unasked.
- **Re-drive the real path.** If the repo has a verify-* skill (in `.claude/skills/` or `.agents/skills/`), drive the affected journeys with [live run](<${CLAUDE_PLUGIN_ROOT}/playbooks/live-run/PLAYBOOK.md>) before opening the PR.

Report in plain words first: the cause, the fix, and the before-and-after evidence. Keep what you demonstrated apart from what you suspect. End with `Live run: done | skipped (reason)` and `Method: ostack:bug-fix`.

## Principles

Read a principle only when its situation comes up.

| Situation | Read |
| --- | --- |
| The symptom's origin or the right place to intervene is unclear | [Fix root causes](<${CLAUDE_PLUGIN_ROOT}/principles/fix-root-causes/PRINCIPLE.md>) |
| Two fixes on the same assumption have failed | [Attack the premise](<${CLAUDE_PLUGIN_ROOT}/principles/attack-the-premise/PRINCIPLE.md>) |
| The regression test's assertions need choosing | [Test behavior](<${CLAUDE_PLUGIN_ROOT}/principles/test-behavior-not-implementation/PRINCIPLE.md>) |
| Retries, restarts, or partial runs are involved | [Make operations idempotent](<${CLAUDE_PLUGIN_ROOT}/principles/make-operations-idempotent/PRINCIPLE.md>) |
| Several actors write the affected state | [Separate shared state](<${CLAUDE_PLUGIN_ROOT}/principles/separate-before-serializing-shared-state/PRINCIPLE.md>) |
| The fault comes from state variants or the data's shape | [Model the domain](<${CLAUDE_PLUGIN_ROOT}/principles/model-the-domain/PRINCIPLE.md>) |
| The fix changes behavior other code or deployments consume | [Preserve contracts](<${CLAUDE_PLUGIN_ROOT}/principles/preserve-contracts/PRINCIPLE.md>) |
| The report is really a changed requirement | [Redesign from first principles](<${CLAUDE_PLUGIN_ROOT}/principles/redesign-from-first-principles/PRINCIPLE.md>) |
| The user wants the mistake prevented from recurring | [Encode lessons in structure](<${CLAUDE_PLUGIN_ROOT}/principles/encode-lessons-in-structure/PRINCIPLE.md>) |
| Only indirect evidence (logs, self-reports, proxies) supports the fix | [Prove it works](<${CLAUDE_PLUGIN_ROOT}/principles/prove-it-works/PRINCIPLE.md>) |
