# coulsontl/ai-toolbox

> **Desktop application** that centralises the configuration of AI coding assistants on Windows, macOS and Linux.

## The problem
Each coding assistant has its own configuration files, providers, MCP and skills.
Switching from one to another by hand is tedious and error-prone.

## What it actually does
The interface manages providers and models for OpenCode, Claude Code, Codex, Gemini CLI and many others.
It adds a local proxy with protocol conversion and failover, management of MCP servers, skills and sessions, WSL and SSH synchronisation, and backups.

## How it is wired
```mermaid
flowchart TD
  A["web/App.tsx"] --> B["web/features"]
  B --> D["web/services"]
  D --> F["tauri/src : commandes Rust"]
  G["tauri/resources"] --- F
  I["cli/src"] --> F
```

## Trying it
```bash
brew tap coulsontl/ai-toolbox https://github.com/coulsontl/ai-toolbox
brew install --cask coulsontl/ai-toolbox/ai-toolbox
pnpm install
pnpm tauri dev
```

## Cost and gotchas
The application is free; model calls go through your accounts and keys.
It writes to config files and handles OAuth tokens: back up first. On macOS, the README asks you to remove the quarantine attribute.

## What it is not
It is neither a coding assistant nor a model provider.
The Notes module is still in progress, and auto-update does not work under Scoop.

## Alternatives
- cc-switch: cited in the acknowledgements, narrower if only provider switching interests you.
- skills-hub: cited in the acknowledgements, for managing skills only.

## For you
Watch if you juggle several coding assistants, but the application touches your credentials and its maintainers are few.
