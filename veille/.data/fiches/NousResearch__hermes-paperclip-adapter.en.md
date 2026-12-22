# NousResearch/hermes-paperclip-adapter

> **Adapter** that runs the Hermes agent as an employee in the Paperclip orchestrator.

## The problem
Paperclip cannot drive Hermes without a bridge: launching, sessions, costs and display have to be handled.

## What it actually does
Runs `hermes chat -q` at every heartbeat and returns results, cost and usage to Paperclip.
Turns raw output into readable tool cards and resumes previous sessions.
Merges Paperclip skills with those in `~/.hermes/skills/`.

## How it is wired
```mermaid
flowchart TD
  A["src/index.ts"] --> C["src/server/index.ts"]
  C --> D["server/execute.ts"]
  C --> E["server/detect-model.ts"]
  C --> F["server/skills.ts"]
  D --> I["ui/parse-stdout.ts"]
  A --> H["ui/build-config.ts"]
```

## Trying it
```bash
npm install hermes-paperclip-adapter
pip install hermes-agent
```

## Cost and gotchas
A model provider key at your expense, Python 3.10 or later and a Paperclip server to modify.
The agent has access to the terminal and files: restrict the toolsets. Little activity since April 2026.

## What it is not
Neither the agent nor the orchestrator, only the bridge between the two.
The comparison with Claude Code and Codex in the README comes from the publisher.

## Alternatives
None named in the README.

## For you
Watch if you are evaluating agent orchestration: only useful with Paperclip, and 143 open issues call for caution.
