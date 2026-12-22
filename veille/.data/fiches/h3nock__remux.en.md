# h3nock/remux

> **Native iOS client to drive remote tmux sessions, designed for mobile.**

## The problem
Following from a phone a job launched on a server via tmux is painful.
Seeing a remote file or development server is even more so.

## What it actually does
Direct SSH connection, with no relay or account, with keys kept in the iOS keychain.
Manages tmux sessions, windows and panes, a command palette (including Claude Code and Codex) and local dictation.
Previews remote files and localhost URLs, and sends photos and files.

## How it is wired
```mermaid
flowchart TD
  YML["project.yml"] --> PROJ["Remux.xcodeproj"]
  PROJ --> SRC["RemuxApp/Sources"]
  GK["fetch_ghosttykit.sh"] --> SRC
  KEY["install_authorized_key.sh"] --> SRC
  T1["RemuxAppTests"] --> SRC
  T2["RemuxAppUITests"] --> SRC
```

## Trying it
Public beta on TestFlight. From source:
```bash
scripts/fetch_ghosttykit.sh
xcodegen generate
```

## Cost and gotchas
You need a server reachable over SSH with tmux.
Building requires a Mac, Xcode with the iOS 18 SDK and XcodeGen.

## What it is not
Not an Android terminal nor a hosted service.
It is a recent beta, by a single author.

## Alternatives
None named in the README.

## For you
Watch if you have an iPhone: useful to follow a training run or an agent under tmux, but still in beta.
