# CodingWonders/MicroWin

> **Windows tool** that customises a Windows installation image, for experienced administrators.

## The problem
Slimming down and preparing a Windows image by hand with the system tools is long and risky.

## What it actually does
A C# rewrite of MicroWin, which came out of WinUtil, with a Windows Forms interface.
`MainForm` drives functions that rely on tools such as `oscdimg.exe`.
The documentation is published with Hugo.

## How it is wired
```mermaid
flowchart TD
  ps1["Microwin.ps1"] --> main["MainForm.cs"]
  main --> state["AppState.cs"]
  main --> func["functions/"]
  func --> cls["Classes/"]
  func --> tools["tools/oscdimg.exe"]
  hugo["hugo.toml"] --> cont["content/"]
```

## Trying it
```bash
powershell -ExecutionPolicy Bypass -Command "iwr -useb https://raw.githubusercontent.com/CodingWonders/MicroWin/refs/heads/main/Microwin.ps1 | iex"
```

## Cost and gotchas
Administrator rights. The command runs a remote script without verification.
Unsigned binary; the README asks you to disable the antivirus or add an exclusion.

## What it is not
Not a tool for beginners, the author says so explicitly.
Not a tool for learning system administration.

## Alternatives
- DISMTools: recommended by the author for learning system management.
- WinUtil: MicroWin's original project.

## For you
Skip: Windows customisation unrelated to data, and an unsafe installation procedure.
