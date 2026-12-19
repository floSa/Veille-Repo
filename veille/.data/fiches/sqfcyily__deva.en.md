# sqfcyily/deva

> Local desktop AI agent where a conversation can turn into a team of roles working in parallel.

## The problem
A single coding assistant handles poorly the jobs that split across several folders, stacks or contexts.

## What it actually does
Electron application: roles, team members with separate contexts, sub-agents, scheduled tasks, `SKILL.md` skills, MCP servers, local memory, built-in browser, rollback with `/rewind`. Data stays in `~/.deva`. A built-in role ("小码酱") targets model jailbreaking and reverse engineering.

## How it is wired
Simplified diagram based on the card, no diagram provided.
```mermaid
flowchart LR
  A["Conversation"] --> B["Rôle principal"]
  B --> C["Membres (sessions séparées)"]
  B --> D["Sous-agents"]
  B --> E["Skills / MCP"]
  B --> F["Fournisseur de modèle"]
```

## Trying it
```bash
pnpm install
pnpm dev
pnpm typecheck
pnpm package:linux
```
Binaries in the Releases (Windows, macOS, Linux installers).

## Cost and gotchas
A model provider API key is at your expense. No authorization prompt: files and commands run without validation, so use it under version control. Installers are unsigned. The Feishu and Telegram bots route messages through their servers.

## What it is not
Not a simple assistant: features for bypassing model and software protections are put forward, to be avoided if you do not want them. The effects of a command are not undone by `/rewind`.

## Alternatives
No alternative named in the README.

## For you
Watch: the local multi-agent architecture is instructive, but the lack of safeguards and the jailbreak role call for a sandboxed trial.
