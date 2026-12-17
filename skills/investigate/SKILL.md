---
name: investigate
description: "Explain how code works, why it was built that way, or what happened at runtime, without changing it. Use for questions like \"how does X work\", \"why is it like this\", \"where does this come from\", or reading logs, traces, and git history to explain an event."
---

# Investigate

Answer the question as you normally would. This skill changes these defaults:

- **Read-only.** Leave product code unchanged unless a change was also requested.
- **Use the record for "why" questions.** Read the commits, PRs, and linked issues that introduced the code before inferring intent from its shape.
- **Use the artifact for runtime questions.** Read the supplied trace, profile, or log before capturing a new one.
- **Label each claim** as observed (with its file, line, or artifact), taken from history, or inferred. Stop when the question is answered or the next observation needs something you do not have, and say what.

## Principles

Read a principle only when its situation comes up.

| Situation | Read |
| --- | --- |
| Ownership or state representation is central to the answer | [Model the domain](${CLAUDE_PLUGIN_ROOT}/principles/model-the-domain/PRINCIPLE.md) |
| Two explanations on the same assumption have failed | [Attack the premise](${CLAUDE_PLUGIN_ROOT}/principles/attack-the-premise/PRINCIPLE.md) |
| It is unclear whether an observation supports the conclusion | [Prove it works](${CLAUDE_PLUGIN_ROOT}/principles/prove-it-works/PRINCIPLE.md) |
