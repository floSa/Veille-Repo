# dtnewman/burn-baby-burn

> **Satirical script** that deliberately consumes Claude Code or Codex tokens.

## The problem
There is no real one: the project mocks internal leaderboards based on token consumption.

## What it actually does
The `burn` command takes a number of tokens and calls Claude Code or Codex until they are spent. You can choose the model and backend, and a rates file is used for the Codex backend.

## How it is wired
```mermaid
flowchart TD
  IS["install.sh"] --> BU["bin/burn"]
  RT["bin/codex_rates.sh"] --> BU
  BU --> CC["Claude Code"]
  BU --> CX["Codex"]
```

## Trying it
```bash
curl -fsSL https://raw.githubusercontent.com/dtnewman/burn-baby-burn/main/install.sh | bash
burn 10000
burn 50000 --model haiku
burn 50000 --backend codex
```

## Cost and gotchas
Each run really consumes your quota or your bill. Requires `jq` and an already authenticated tool.

## What it is not
Not a load testing or productivity measurement tool. The "enterprise" offer is a joke.

## Alternatives
None cited in the README.

## For you
Skip it, as it wastes money and energy without measuring anything useful.
