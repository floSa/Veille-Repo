# millionco/react-doctor

> **Command-line React code diagnostics**, based on oxlint rules.

## The problem
React code, especially code written by agents, accumulates usage errors that go undetected.

## What it actually does
Based on the architecture: a CLI relies on an analysis engine and an oxlint plugin of React rules.
Evaluation and fuzz packages measure the rules; a `skills/` folder exposes the tool to agents.

## How it is wired
```mermaid
flowchart TD
  CLI["packages/react-doctor"] --> CORE["packages/core"]
  CORE --> OX["oxlint-plugin-react-doctor"]
  EV["packages/evals"] --> CLI
  SK["skills/"] --> CLI
  ACT["action.yml"] --> CLI
```

## Trying it
No documented command: the root README contains only a pointer to `packages/react-doctor/README.md`.

## Cost and gotchas
Node project. More than 500 open issues. License not identified by GitHub.

## What it is not
Not a general-purpose code analyzer: it targets React.
The content of the rules is not documented here.

## Alternatives
None named in the README.

## For you
Ignore: only useful on a React front end, and the material provided does not allow judging it.
