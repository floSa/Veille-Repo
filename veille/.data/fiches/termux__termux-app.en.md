# termux/termux-app

> **An Android terminal with a Linux environment, to develop and administer from a phone.**

## The problem
Android offers no Linux shell with a package manager.
Without it, there are no scripts or command-line tools on the phone.

## What it actually does
The application opens shell sessions in a pseudo-terminal and displays their output.
Packages are installed with `apt` or `pkg` and are maintained in the termux/termux-packages repository.
Companion apps add Android APIs, automatic startup, widgets or Tasker.

## How it is wired
```mermaid
flowchart TD
  ACT["TermuxActivity.java"] --> SVC["TermuxService.java"]
  SVC --> SM["TermuxShellManager.java"]
  SM --> SESS["TermuxSession.java"]
  SESS --> PTY["TerminalSession.java"]
  PTY --> EMU["TerminalEmulator.java"]
  ACT --> VIEW["TerminalView.java"]
```

## Trying it
No installation command documented: you install an APK from F-Droid or the GitHub releases.
```bash
logcat -d > logcat.txt
```

## Cost and gotchas
Android 12 and later may kill processes beyond 32 or those too CPU-hungry.
Do not mix installation sources (different signatures), and GitHub builds are signed with a public test key.

## What it is not
This repository contains only the application, not the installable packages.
The Google Play version is an experimental branch, from a separate repository, with missing features.
The project is looking for maintainers for the application.

## Alternatives
No equivalent alternative named in the README.

## For you
Skip it for data or MLOps work: handy for troubleshooting over SSH from a phone, unrelated to training or deploying models.
