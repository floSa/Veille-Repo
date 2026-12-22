# danieldaeschle/rusty-teams

> **Unofficial native Microsoft Teams client, written in Rust, for Windows, Linux, macOS.**

## The problem
The official client is heavy and poorly suited to some Linux environments.

## What it actually does
It signs in through a hidden Teams page and reuses its tokens to call Graph and the chat service.
It keeps a SQLite cache with offline full-text search.
A local MCP server, disabled by default, lets an agent read conversations and suggest replies that you send yourself.
Calls are announced as still unstable.

## How it is wired
```mermaid
flowchart TD
  AP["crates/app"] --> STA["crates/app-state"]
  STA --> CH["crates/chatsvc"]
  STA --> CA["crates/calling"]
  CH --> CO["crates/core"]
  CA --> CO
  CO --> MS["Services web de Teams"]
```

## Trying it
```bash
curl -fsSL https://rusty-teams.app/install.sh | sh
```

## Cost and gotchas
A Microsoft Teams account is required; on macOS the app is not notarised.
The sign-in session is kept on disk, to be checked against your company's security policy.

## What it is not
Neither affiliated with Microsoft nor guaranteed: the web APIs used can change at any time. For an important call, keep the official client.

## Alternatives
No other repository named; the README cites Teams web and the official app as fallbacks.

## For you
Worth watching for its cautious MCP server (reading and drafts), but too young for your work machine.
