# therepanic/openleetcode

> **Local judge for LeetCode problems with open test sets, for practicing offline.**

## The problem
The online judge keeps its tests closed and imposes its platform.

## What it actually does
The Haskell CLI finds the problem manifest, builds a harness per language and runs it on Piston.
The verdict is computed locally.
Twelve languages have a template.

## How it is wired
```mermaid
flowchart TD
  CLI["cli/Main.hs"] --> CMD["CLI/Commands.hs"]
  CMD --> CFG["CLI/Config.hs"]
  CMD --> T["tests/ manifestes"]
  CMD --> RT["runtimes - gabarits"]
  RT --> P["backends/piston"]
  CMD --> CORE["Core/Types.hs"]
```

## Trying it
```bash
curl -fsSL https://raw.githubusercontent.com/therepanic/openleetcode/main/install.sh | sh
openleetcode download all
openleetcode submit ./two_sum.py --id 1
docker compose -f backends/piston/docker-compose.yml up -d
```

## Cost and gotchas
Free (Unlicense). Docker required for Piston, slow on first startup.
The install script is executed straight from the network: read it first.

## What it is not
Not LeetCode's official tests, and some manifests are uneven according to the README.

## Alternatives
None named in the README.

## For you
Watch if you are preparing for interviews or want a code benchmark to evaluate LLMs; check the quality of the tests first.
