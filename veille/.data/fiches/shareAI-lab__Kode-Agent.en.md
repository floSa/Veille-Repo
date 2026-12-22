# shareAI-lab/Kode-Agent

> Multi-model **terminal code agent**, with a README identical to Kode-cli's.

## The problem
A code assistant limited to a single model does not let you trade off cost against capability.

## What it actually does
Edits code, runs commands and delegates to sub-agents with one model per role.
Supports MCP, skills, plugins and ACP mode.
The directory tree is the same as Kode-cli's.

## How it is wired
```mermaid
flowchart TD
  cli["apps/cli"] --> core["packages/core"]
  server["apps/server"] --> core
  core --> tools["packages/tools"]
  core --> config["packages/config"]
  build["scripts/build-binary.mjs"] --> cli
  sec["scripts/seccomp"] --> rt["packages/runtime"]
```

## Trying it
```bash
npm install -g @shareai-lab/kode
kode --safe
kode models list
```

## Cost and gotchas
"YOLO" mode by default, with no permission checks. You pay for a provider's API key.

## What it is not
It is not a separate project to evaluate: the README and links point to Kode-CLI.

## Alternatives
None named in the README.

## For you
Skip: an apparent duplicate of Kode-cli, one entry is enough to follow it.
