# anthropics/formal-math

> Machine-verified Lean 4 formalizations, published by Anthropic, for mathematicians and formal proof researchers.

## The problem
Results announced in research papers are slow to verify by hand; a machine-verified proof removes that doubt.

## What it actually does
Six standalone Lake projects: zeta23, 3sum-apsp, eth, vp-vnp, lattices, isp-hilbert-spaces. Each has its statement (Challenge.lean), its proof (Solution.lean) and its comparator configuration. CI checks `lake build` with no `sorry` outside the statements, then the Palomar registry check. Several projects are attributed to Claude; the announced results are those of the README, not verified here.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart TD
  CH["Challenge.lean"] --> CMP["comparator.json"]
  SOL["Solution.lean"] --> LB["lake build"]
  LB --> CI["lean-projects.yml"]
  CMP --> CHK["comparator-check.sh"]
  CI --> CHK
  CHK --> OK["Your solution is okay!"]
```

## Trying it
```bash
cd <sous-dossier> && bash ../.github/scripts/comparator-check.sh
```
The README specifies building from the project's subfolder; the `lake build` command is cited there as the CI criterion.

## Cost and gotchas
Free. Each project pins its Lean and Mathlib version, so several toolchains must be installed. Required resources: not documented. License not declared in the catalog.

## What it is not
Not a reusable library: these are proofs. `lattices/` is not submitted to Palomar for now.

## Alternatives
No alternative named in the README.

## For you
Worth watching: a reference for seeing Lean used in CI, but of no direct use for everyday data / AI work.
