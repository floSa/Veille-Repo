# shareAI-lab/Kode-cli

> Multi-model **terminal code agent**, compatible with AGENTS.md and `.claude` files.

## The problem
Assistants tied to a single model prevent splitting tasks according to each model's cost and strengths.

## What it actually does
Reads the repository, edits files, runs commands, delegates to sub-agents.
Separate model pointers for main, subtasks, compaction and quick.
MCP servers, skills, plugins, ACP mode.

## How it is wired
```mermaid
flowchart TD
  cli["apps/cli"] --> core["packages/core"]
  web["apps/web"] --> server["apps/server"]
  server --> core
  core --> tools["packages/tools"]
  core --> skills["packages/builtin-skills"]
  core --> config["packages/config"]
  cli --> rt["packages/runtime"]
```

## Trying it
```bash
npm install -g @shareai-lab/kode
kode --safe
kode -p "explain this function" path/to/file.js
```

## Cost and gotchas
"YOLO" mode by default: all permissions are bypassed. Use `--safe`. You pay for model calls.

## What it is not
The sandbox is only active in safe mode or via an environment variable, on Linux with `bwrap`.
It is not a model: you need one accessible through an API.

## Alternatives
None named in the README.

## For you
Keep an eye on it for multi-model routing; the permissionless default rules out launching it on a sensitive project.
