---
name: performance
description: "Load before working on anything slow, backed up, or heavy (latency, throughput, queues, CI run time, memory, cost) or before trusting a speedup number, even mid-task and alongside project skills. Needs a baseline and a same-metric before and after."
---

# Performance

This skill changes these defaults:

- **Measure before you read for causes.** Take a baseline with [measure](<${CLAUDE_PLUGIN_ROOT}/playbooks/measure/PLAYBOOK.md>) and keep its commands and raw runs. Do not claim a bottleneck from reading code.
- **Name the limiter from a profile** or counters taken during a run, and map it to code.
- **Try the cheapest kind of fix first.** Don't do the work. Don't do it twice. Do it less often, later, or off the hot path. Only then do it faster. Stop when the target is met.
- **One intervention at a time.** Re-measure on the same workload, run the correctness checks, and revert interventions that did not pay. Use [prototype](<${CLAUDE_PLUGIN_ROOT}/playbooks/prototype/PLAYBOOK.md>) when a runtime assumption needs an experiment first.
- **Report what the runs support.** Lead with the outcome in plain words, then baseline and final values with units, run count, spread, and the limiter. A gap inside the noise is no difference. For a campaign, keep a hypothesis, result, and keep-or-revert log. End with `Method: ostack:performance`.

## Principles

Read a principle only when its situation comes up.

| Situation | Read |
| --- | --- |
| A measured result needs judging or interpreting | [Explain the number](<${CLAUDE_PLUGIN_ROOT}/principles/explain-the-number/PRINCIPLE.md>) |
| The fix changes the data's representation | [Model the domain](<${CLAUDE_PLUGIN_ROOT}/principles/model-the-domain/PRINCIPLE.md>) |
| The fix changes concurrent ownership | [Separate shared state](<${CLAUDE_PLUGIN_ROOT}/principles/separate-before-serializing-shared-state/PRINCIPLE.md>) |
| The fix changes behavior other code consumes | [Preserve contracts](<${CLAUDE_PLUGIN_ROOT}/principles/preserve-contracts/PRINCIPLE.md>) |
| Several interventions need ordering | [Sequence verifiable units](<${CLAUDE_PLUGIN_ROOT}/principles/sequence-verifiable-units/PRINCIPLE.md>) |
