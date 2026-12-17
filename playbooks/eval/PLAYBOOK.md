# Eval

Use to decide whether a change to agent guidance (a skill, principle, CLAUDE.md line, or prompt) changes what agents produce. Inputs are the variant, the decision it informs, and the budget. Scale the design to the change: a mechanical fix needs no eval, and each control below earns its place only if it could change the decision.

1. **Preregister.** Before any run, freeze the variants, the tasks, the deterministic checks, any rubric, the exclusion rule, and the promote threshold. Pair the variant with an unmodified control on identical task and model cells. Add a negative-control task where the change could over-trigger or bloat unrelated work. For a multi-part change, ablate (leave one part out, or keep a minimal subset) so dead clauses do not ride along.
2. **Blind the candidates.** Each candidate gets its own working directory with the variant in place and a prompt a user would actually type. No `eval`, `test`, `judge`, `rubric`, `score`, `benchmark`, or `candidate` in any name or prompt it sees, no mention of other candidates, and no request to list which skills or files it used.
3. **Pilot once.** Run the baseline on one task to rule out a ceiling or floor before scaling up.
4. **Run.** Start each candidate as a fresh subagent or session. Run at least two trials per cell when run-to-run variance could flip the verdict, and report the spread.
5. **Grade deterministically first.** Run the checks before any judge. Use a judge model only for what checks cannot decide, preferably from another vendor. It sees outputs by neutral label, never model or variant name. For pairwise judging, run both orders and count a flip as a tie, and check whether the winner is simply longer.
6. **Audit transcripts, not self-reports.** Read each run's transcript (Claude Code keeps them under `~/.claude/projects/`; read only this project's) to confirm the treatment actually opened the variant and no run read another run, git history, or a sibling branch. Report totals over every assigned run before any filtered slice.
7. **Read the outputs yourself** and compare with the judge. Disagreement means a biased judge or an ambiguous rubric. When the output is prose or judgment, show the user blinded baseline and variant pairs.

Report the variant, checks and rubric, per-run notes, the judge's verdict, your synthesis, and whether to promote, trim, or reject the variant.
