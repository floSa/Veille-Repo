# Prism-Shadow/penguin-harness

> Agent platform that shares tokens and memory across agent applications and improves them on its own through RSI algorithms.

## The problem
Each agent is cobbled together separately, with its own memory, keys and cost. Improving it means rewriting prompts, skills and tools by hand.

## What it actually does
A desktop app, a web app, a CLI and an SDK on a single base. A hub of applications created from one sentence, a plugin marketplace, browsing and computer use by agents, searchable memory, a vault for keys, a sandbox, scheduled tasks, Feishu/Telegram/QQ/WeChat bots, a per-model cost center. A self-evolution workshop (OPRO, APE, ACE, more than twenty algorithms) keeps a version only if its score rises on a benchmark.

## How it is wired
Simplified diagram based on the card, no diagram provided.
```mermaid
flowchart TD
  A[Appli bureau Web CLI SDK] --> B[penguin-core]
  B --> C[Agents et applications]
  B --> D[Mémoire et Vault]
  B --> E[Modèles 1000+ providers]
  C --> F[Atelier auto-évolution]
  B --> G[Sandbox outils MCP]
```

## Trying it
```bash
npm install -g @prismshadow/penguin-cli
penguin web
penguin chat
penguin run -m "Analyze data.csv and summarize quarterly sales"
```

## Cost and gotchas
Models and tokens are at your expense; add a model in the Models page. Node 24 for npm. The installers are `curl | sh`. The repo has 190 open issues and is five months old.

## What it is not
The cost ratios (1/70 of Claude Code, 1/58 of Codex) are the author's own: the README gives no protocol. The "under 2 dollars" to tune an agent is a promise not verified here.

## Alternatives
Claude Code and OpenAI Codex, cited as cost comparison references: more established, without the self-evolution.

## For you
Keep an eye on it: the self-evolution workshop on benchmarks bears directly on agent evaluation, but you must reproduce the cost measurements before believing them.
