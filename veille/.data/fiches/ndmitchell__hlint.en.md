# ndmitchell/hlint

> Tool that suggests improvements for Haskell code, for Haskell developers.

## The problem
Haskell code contains clumsy or redundant constructions that a manual review spots poorly.

## What it actually does
Analyses each module in isolation and proposes replacements (for example `concatMap` instead of `concat (map ...)`), with an error, warning or suggestion level. Configured through `.hlint.yaml`, with custom rules, an HTML report, SARIF output, and automatic application via `--refactor`. Integrated into several editors, IDEs and CI systems.

## How it is wired
```mermaid
flowchart TD
  A["src/Main.hs"] --> B["src/CmdLine.hs"]
  B --> C["src/HLint.hs"]
  D["data/hlint.yaml"] --> C
  C --> E["src/GHC/All.hs"]
  E --> F["src/Apply.hs"]
  F --> H["src/Hint/Match.hs"]
  H --> J["src/Idea.hs"]
```

## Trying it
```bash
cabal update
cabal install hlint
hlint . --report
hlint . --default > .hlint.yaml
```

## Cost and gotchas
Free; a licence is present but not identified by GitHub. Installed through cabal, so a Haskell toolchain is required, or a release binary in CI. 339 open issues.

## What it is not
Not a type checker: it ignores types and names in scope. Some suggestions can change semantics (laziness, default types).

## Alternatives
No alternative named in the README (Splint, another source plugin, is cited as an integration).

## For you
Ignore: a Haskell linter, irrelevant outside that language.
