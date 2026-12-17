# Statechart

This directory is the checking and charting toolkit for formal verification: TLC model checking of a TLA+ spec, and an audit of a Lean 4 proof. The statechart directory is the directory containing this file. Ordinary diagrams do not need it.

```sh
<statechart directory>/scripts/statechart SPEC.tla [--config FILE] [--view FILE] [--out DIR]
<statechart directory>/scripts/statechart FILE.lean THEOREM [--view FILE] [--tactics] [--out DIR]
```

The wrapper needs Node 22.18+ (22.x) or 23.6+, Bun 1.1.5+, or Deno 2+. On native Windows, run `node --disable-warning=ExperimentalWarning <statechart directory>/scripts/statechart.ts` instead. `--out` must be new or empty; point it at a scratch directory unless you are maintaining an existing model. Exit 0 means every rule holds or the proof is clean, 1 means a finding, 2 means the tool could not run.

**TLA+.** Read the [TLA+ operating guide](references/tla-guide.md) before writing a spec, a view, or interpreting a run. The first run needs network access and mise to provision Java and TLC.

**Lean 4.** The file must pin Lean `v4.34.1` (or have no `lean-toolchain`). The toolchain comes from `LEAN_SYSROOT`, then `lean` and `lake` on `PATH`, then a pinned mise install. A run on a Lake package writes `.lake/` in place, so copy the package to a scratch directory first. Output is `lemmas.mmd` (dependency graph), `proof.mmd` (proof tree), `report.md`, and `facts.json`. Exit 1 means `sorry`, a failing step, an open goal, native computation such as `native_decide`, or a custom axiom. A `--view` module exporting `title`, `lemma(info)`, `group(info)`, `branch(info)`, or `caseLabel(tag, info)` supplies plain-English labels; it cannot change a trust verdict.

Keep models faithful to the code's atomic steps, and never weaken a property or proof obligation to make it pass. Explain each counterexample or gap in the system's own terms, replay it against the real code where possible, and separate model errors from product bugs. Show the Mermaid chart, each violation path, and the output location, and state the assumptions, bounds, rules not checked, and what the view hides. To render an image, see [render](references/render.md).
