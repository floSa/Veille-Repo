# promptdriven/pdd

> Prompt-driven development: preview and verify a behavior in Claude Code or Codex before generating the code.

## The problem
Intent errors are discovered after the code is generated, leading to costly back-and-forth between code and review.

## What it actually does
Installs as a `/pdd` command in Claude Code, Codex or Antigravity. Prompts remain the source of truth: you adjust them against a live preview, then the agent generates the code, checks it against the prompts and can open a PR. Offline checks exist (`pdd lint`, `pdd draw --check`).

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart LR
  A[Agent: Claude Code / Codex] --> B[/pdd skill]
  B --> C[pdd-cli]
  C --> D[PDD Cloud: Prompt Interpreter]
  C --> E[Aperçu en direct]
  C --> F[Code généré + vérification]
```

## Trying it
```bash
npm install -g @promptdriven/pdd && pdd setup
pdd request-access
pdd doctor
```

## Cost and gotchas
Node.js 22.16 or later. Access to the Prompt Interpreter goes through `gh auth login` then an access request to PDD Cloud: approval required. The cloud pricing is not documented in the README.

## What it is not
Not an autonomous generator: it works inside your agent. Not usable offline for the most part, only lint and draw are.

## Alternatives
No alternative named in the README.

## For you
Worth watching: the idea of prompts verified against the code is interesting, but the dependency on cloud access subject to approval hinders adoption.
