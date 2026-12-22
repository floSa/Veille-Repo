# gnachman/iTerm2

> **Terminal for macOS** replacing Terminal, with tmux integration and AI chat, for developers.

## The problem
The default terminal copes poorly with remote sessions, searching across many tabs and automation.

## What it actually does
Displays tmux windows as native windows and restores sessions after a crash.
Shell integration tracks commands, folders and hosts.
Regex triggers, automatic profiles and a Python API allow automation.
A built-in LLM chat can read the terminal and run commands.

## How it is wired
```mermaid
flowchart TD
  SRC["sources : cœur"] --> MET["sources/MetalRenderer"]
  SRC --> AIT["sources/AITerm"]
  SRC --> BRO["sources/Browser"]
  TP["ThirdParty"] --> SRC
  IT2["it2cli/Sources"] --> API["api/library"]
  COMP["Companion : app iOS"] --> API
```

## Trying it
```bash
git clone https://github.com/gnachman/iTerm2.git
make setup
make paranoid-deps
make
make run
```

## Cost and gotchas
Free; macOS only. Building installs Homebrew, Xcode and Rust: prefer the binary. The AI chat touches terminal content, so configure it carefully.

## What it is not
Not cross-platform.
Issues are handled on GitLab, not on GitHub.

## Alternatives
No alternative named in the README.

## For you
Keep an eye on it if you work on a Mac with remote servers, since tmux integration helps with long training runs; otherwise irrelevant.
