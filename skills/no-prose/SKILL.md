---
name: no-prose
description: "Audit agent-facing prose (CLAUDE.md, AGENTS.md, skills, rules, design docs), replace enforceable rules with code, types, lints, and tests, and prune the rest by blinded ablation. Run only when asked for /no-prose or a guidance audit."
disable-model-invocation: true
---

# No prose

Shrink the guidance agents read to what earns its place. Scope is the repository root, or the files the user names.

1. **Inventory.** List every agent-facing file in scope: `CLAUDE.md` and `AGENTS.md` at any depth, `.claude/skills/**`, `.claude/rules/**`, `.cursor/rules/**`, and docs those files point agents at. Record each file's size, and the total before and after. Classify each claim, not each file: restates code or config, mechanically enforceable, current-model default, or irreducible judgment.

2. **Enforce first, then delete.** Apply [encode lessons in structure](<${CLAUDE_PLUGIN_ROOT}/principles/encode-lessons-in-structure/PRINCIPLE.md>).
    - Delete claims that restate code, types, scripts, or rules a linter or compiler already enforces.
    - Delete claims that describe what a current model does unprompted. When unsure, keep it for step 3 rather than guess.
    - Convert enforceable claims into types, lints whose message names the fix, or tests. Show each fails on a real violation with [negative control](<${CLAUDE_PLUGIN_ROOT}/playbooks/negative-control/PLAYBOOK.md>), then delete the prose completely. Never leave prose beside the check.
    - Keep operational, security, and policy guardrails until real enforcing code exists and passes.
    - Shrink always-loaded files (`CLAUDE.md`, `AGENTS.md`) to survivors no check can catch. Move task-specific judgment into on-demand skills or path-scoped rules.

    If nothing survives, or one short file keeps only concise guardrails, stop and report briefly. If the user asked only for an audit, end with what step 3 would test instead of running it.

3. **Ablate what survives.** Follow [eval](<${CLAUDE_PLUGIN_ROOT}/playbooks/eval/PLAYBOOK.md>). Pick one or two real tasks from the repo with objective checks. Preregister the prune rule, for example: drop the larger text unless its median beats the smaller by a stated margin with no check regressions. Run three fresh replicates each of: (A) current guidance, (B) domain-only guidance, (C) minimal root instructions with no skills or extra docs.

4. **Prune by the rule.** Report the scorecard (medians, spread, check pass rates, bytes before and after), files never opened in any transcript, leaks found, and where text helped or hurt. Delete what failed the preregistered rule without arguing for exceptions. Turn each recurring failure seen across replicates into a test, type, or lint, not new prose.
