# Outcome-Oriented Execution

Apply during planned rewrites and migrations with explicit phase boundaries.

Optimize for the verifiable end state, not smooth intermediate states. Keeping every step fully stable breeds temporary compatibility code that becomes permanent.

- Intermediate breakage is acceptable when it is planned, scoped, and reversible. Declare where it is allowed.
- Keep fast checks running on the areas you are actively touching.
- Require full static and runtime verification at the end of the plan.
