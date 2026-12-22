# kitknox/rootshell

> **SSH terminal for Apple devices**, with tracking of coding agents and long-running commands.

## The problem
Watching remote sessions and agents waiting for an answer from a phone is painful.

## What it actually does
GPU-rendered terminal via libghostty, native SSH, Mosh and tssh, tmux and herdr control.
An inbox detects Claude Code or Codex and sends encrypted notifications.
It adds VPN over SSH, file management, Kubernetes, cloud providers and an AI agent.

## How it is wired
```mermaid
flowchart TD
  APP["RootShellApp.swift"] --> SES["TerminalSessionController.swift"]
  SES --> TERM["Ghostty.swift"]
  SES --> TMUX["TmuxController.swift"]
  SES --> ATT["AgentAttentionCenter.swift"]
  AI["AIAgentExecutor.swift"] --> PROV["AIProvider.swift"]
  CLI["rootshell-notify"] --> PUSH["PushAPIClient.swift"]
```

## Trying it
```bash
brew tap kitknox/rootshell
brew install --cask rootshell
```

## Cost and gotchas
Free application; the AI agent and voice consume your keys with the providers.
Some features are in beta or reserved for non-sandboxed macOS.

## What it is not
It is not available on Linux, Windows or Android.
It is not a coding agent: it tracks those running elsewhere.

## Alternatives
None named as a replacement in the README.

## For you
Watch it if you have an iPad or an iPhone, because tracking agents and jobs remotely is useful.
