---
name: verify
description: "Load before calling a change done or opening its PR when the repo has a verify-* skill or feature map, and when asked to verify, test end to end, or check parity. Drives the real app alongside project skills and keeps evidence."
---

# Verify

This skill changes these defaults:

- **Use the project's harness.** Look for a verify skill (`.claude/skills/verify-*` or `.agents/skills/verify-*`), feature map, or run instructions first. If none exists, say so and point at `/ostack:create-verification-skill`; do not generate one unasked.
- **Drive the real user path** with [live run](<${CLAUDE_PLUGIN_ROOT}/playbooks/live-run/PLAYBOOK.md>), not internal setters, test-only endpoints, or unit tests standing in for the journey.
- **Cover what the map lists.** When a feature map exists, drive every affected journey, not the most convenient entry point.
- **Match references exactly** with [compare artifacts](<${CLAUDE_PLUGIN_ROOT}/playbooks/compare-artifacts/PLAYBOOK.md>), and check numbers with [measure](<${CLAUDE_PLUGIN_ROOT}/playbooks/measure/PLAYBOOK.md>).
- **Keep evidence** at a named location, and classify each failure as doc drift, harness gap, product defect, or blocked with its prerequisite. Fix verification docs or helpers in scope; report product defects unless fixing them was asked.

Report each journey as verified, failed, or blocked, in plain words, with evidence locations and the gaps you could not check. End with `Method: ostack:verify`.

## Principles

Read a principle only when its situation comes up.

| Situation | Read |
| --- | --- |
| Coverage or assertions are uncertain | [Test behavior](<${CLAUDE_PLUGIN_ROOT}/principles/test-behavior-not-implementation/PRINCIPLE.md>) |
| A quantitative result needs interpreting | [Explain the number](<${CLAUDE_PLUGIN_ROOT}/principles/explain-the-number/PRINCIPLE.md>) |
| Only indirect evidence supports the result | [Prove it works](<${CLAUDE_PLUGIN_ROOT}/principles/prove-it-works/PRINCIPLE.md>) |
| A correction would change verification artifacts other workflows use | [Preserve contracts](<${CLAUDE_PLUGIN_ROOT}/principles/preserve-contracts/PRINCIPLE.md>) |
