# dafny-lang/dafny

> Verified programming language that proves code meets its specifications, for critical software.

## The problem
Tests do not catch every late bug; you want proof that the code meets its specification.

## What it actually does
You write code and specifications (pre- and postconditions, invariants, proofs) in the same language. The verifier flags errors as you type and shows counterexamples. The code compiles to C#, Go, Python, Java or JavaScript. Supports classes, traits, inductive types and lambdas.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart LR
  S["Code + spécifications Dafny"] --> V["Vérificateur"]
  V --> K["Erreurs et contre-exemples"]
  S --> C["Compilateur"]
  C --> T["C#, Go, Python, Java, JavaScript"]
  I["Extension VS Code"] --> S
```

## Trying it
No documented command: the README points to installing the Visual Studio Code extension or the CLI, via the documentation site.

## Cost and gotchas
Free. Learning curve: you have to write specifications and invariants. A license is present but not identified by GitHub. 1,482 open issues.

## What it is not
Not a linter or a testing tool: it proves properties that you write. The proof only covers what the specification says.

## Alternatives
The README cites influences (Coq, VeriFast, Eiffel) but no alternatives to adopt instead.

## For you
Watch: relevant for critical code (algorithms, protocols), little for common data or ML pipelines.
