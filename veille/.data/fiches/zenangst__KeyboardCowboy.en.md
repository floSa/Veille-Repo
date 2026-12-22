# zenangst/KeyboardCowboy

> **Keyboard automation** for macOS, for users who want mouse-free workflows.

## The problem
Repetitive actions on a Mac force you through the mouse and menus.

## What it actually does
Binds shortcuts, leader sequences or application launches to workflows.
Commands launch applications and scripts, open URLs, type text, drive menus and windows.
Data is stored locally, with no collection according to the README.

## How it is wired
```mermaid
flowchart TD
  TUIST["Project.swift et Tuist"] --> APP["App/Sources"]
  APP --> XPC["XPC/Sources"]
  LASSO["LassoService"] --> XPC
  WF["v4/WorkflowEditor"] --> FEAT["v4/Features"]
  FEAT --> SERV["v4/Service"]
  TRIG["v4/Triggers"] --> SERV
```

## Trying it
```bash
brew install tuist
tuist install
tuist generate
```

## Cost and gotchas
macOS 13 or later. Building requires a `.env` file with an Apple team identifier. The application's price is not documented in the README.

## What it is not
Not cross-platform.
Inactive in password fields and secure input.

## Alternatives
No alternative named in the README.

## For you
Skip it: macOS desktop productivity, no value for data or MLOps work.
