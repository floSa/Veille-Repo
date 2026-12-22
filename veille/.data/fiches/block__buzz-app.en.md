# block/buzz-app

> **Desktop team messaging where local AI agents reply in conversations.**

## The problem
Coding agents live in a terminal isolated from the team.
Their exchanges are not shared with the discussions.

## What it actually does
Channels and direct messages, with Claude, Codex, Goose or Pi agents launched on your machine.
The agents can run commands and modify files in `~/.buzz`.
Extensible through plugins; a `buzz` command line is provided. Identity is a private key stored in the keychain.

## How it is wired
```mermaid
flowchart TD
  MAIN["src/main.tsx"] --> FEAT["src/features/"]
  PLUG["src/plugins/"] --> FEAT
  FEAT --> TAURI["src-tauri/src/"]
  TAURI --> AGENT["crates/agent-controller"]
  TAURI --> PM["crates/plugin-manager"]
  TAURI --> CRED["crates/credential-store"]
```

## Trying it
```bash
git clone https://github.com/block/buzz-app.git
cd buzz-app
bin/just desktop
```

## Cost and gotchas
The agents require a Claude or OpenAI account, or a provider key. The identity key is not backed up: copy it, otherwise it is lost. The Windows installer is not signed.

## What it is not
Beta version with no stable channel: builds come from `main` and an update can break plugins.
Claude and Codex do not work on Windows. Agents only run while Buzz is open.

## Alternatives
block/buzz: the 0.X version, still available and maintained.

## For you
Watch: sharing agents in a team discussion is interesting for an AI engineer, but the API and builds move too fast.
