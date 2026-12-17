---
name: investigate
description: "Load before explaining how or why code, logs, data, or history works or happened, without changing it, including read-only research, \"is this a real fix?\" and \"look into it but don't change anything\", even mid-task and alongside project skills."
---

# Investigate

Answer the question as you normally would. This skill changes these defaults:

- **Read-only.** Leave product code unchanged unless a change was also requested.
- **Start from the record.** Check commits and PRs for earlier work on the same question. For "why" questions, read the commits, PRs, and linked issues that introduced the code before inferring intent from its shape.
- **Use the artifact for runtime questions.** Read the supplied trace, profile, or log before capturing a new one.
- **Label each claim** as observed (with its file, line, or artifact), taken from history, or inferred. Stop when the question is answered or the next observation needs something you do not have, and say what.

Give the answer in plain words first, then source locations and open questions. End with `Method: ostack:investigate`.

## Principles

Read a principle only when its situation comes up.

| Situation | Read |
| --- | --- |
| Ownership or state representation is central to the answer | [Model the domain](<${CLAUDE_PLUGIN_ROOT}/principles/model-the-domain/PRINCIPLE.md>) |
| Two explanations on the same assumption have failed | [Attack the premise](<${CLAUDE_PLUGIN_ROOT}/principles/attack-the-premise/PRINCIPLE.md>) |
| It is unclear whether an observation supports the conclusion | [Prove it works](<${CLAUDE_PLUGIN_ROOT}/principles/prove-it-works/PRINCIPLE.md>) |
