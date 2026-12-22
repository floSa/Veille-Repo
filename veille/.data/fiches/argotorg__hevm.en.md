# argotorg/hevm

> **Ethereum virtual machine** for symbolic execution and contract equivalence, aimed at developers.

## The problem
Fuzzing only tests samples of inputs and can miss a contract's edge cases.
Paths need to be explored exhaustively.

## What it actually does
Symbolically executes bytecode, checks contract equivalence and runs arbitrary EVM code.
Plays Forge test suites in symbolic mode.
`SymExec` builds expressions that `SMT` and `Solvers` submit to z3 to find counterexamples.
Born from dapptools, taken over by the Ethereum Foundation's formal methods team in 2022.

## How it is wired
```mermaid
flowchart TD
  CL["cli/cli.hs"] --> UT["src/EVM/UnitTest.hs"]
  UT --> SE["src/EVM/SymExec.hs"]
  SE --> EV["src/EVM.hs"]
  SE --> EP["src/EVM/Expr.hs"]
  EP --> SM["src/EVM/SMT.hs"]
  SM --> SV["src/EVM/Solvers.hs"]
  CL --> EQ["src/EVM/Equivalence.hs"]
  EQ --> SM
```

## Trying it
```bash
apt install z3
nix profile install nixpkgs#haskellPackages.hevm
forge clean
forge build --ast
hevm test --prefix test
```

## Cost and gotchas
Free. `z3` must be installed; static binaries target Linux x86 and macOS.
Development goes through nix and cabal (Haskell).

## What it is not
Not a complete security audit: it checks the properties you write.
Symbolic execution is bound by the solver's limits.

## Alternatives
None named as a competitor in the README.

## For you
Watch: the symbolic execution technique is instructive, but its use is limited to Ethereum contracts.
