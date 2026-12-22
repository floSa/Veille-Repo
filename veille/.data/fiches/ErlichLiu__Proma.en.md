# ErlichLiu/Proma

> **Desktop application for AI agents, with projects, memory, skills and MCP.**

## The problem
Terminal agents show little of what they do and mix up contexts. Exploring a side lead pollutes the main conversation.

## What it actually does
Chat, agent and plan modes, with sub-sessions, parallel explorations that can be reported back into the main session, scheduled tasks, built-in terminal and browser. Per-project memory (`AGENTS.md`, `MEMORY.md`). Per-turn diffs and worktree management. Preview of Markdown, PDF and Office documents.

## How it is wired
```mermaid
flowchart TD
  EL["apps/electron"] --> UI["packages/ui"]
  EL --> CORE["packages/core"]
  EL --> SESS["packages/session-core"]
  CLI["apps/cli"] --> CORE
  CORE --> SHA["packages/shared"]
  SESS --> SHA
  PAT["patches/"] --> EL
```

## Trying it
No installation command in the README: download the installer from GitHub Releases (macOS, Windows, `.deb` or AppImage). To contribute, the scripts are run with Bun.

## Cost and gotchas
In the free version, you provide your keys and pay your providers. The author announces slowing down this version in favour of the commercial offer.

## What it is not
Neither a model nor an inference service. AGPL-3.0 requires publishing the modifications of an exposed service, and contributing allows commercial relicensing. Documentation mainly in Chinese.

## Alternatives
None named in the README.

## For you
Worth watching for ideas on managing agent context, but the reduced pace of the free version advises against depending on it.
