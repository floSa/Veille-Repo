# microsoft/terminal

> **Modern Windows terminal** and console host, for command-line users.

## The problem
The historical Windows console offers neither tabs nor correct rendering of Unicode and emojis.

## What it actually does
The repository contains Windows Terminal, with tabs, themes and configuration, and the `conhost.exe` host.
The two share a text buffer, a VT sequence parser and a DirectWrite rendering engine.
It communicates with command-line applications via ConPTY.

## How it is wired
```mermaid
flowchart TD
  app["TerminalApp"] --> core["TerminalCore"]
  core --> parser["terminal/parser"]
  core --> adapter["terminal/adapter"]
  core --> renderer["renderer/atlas"]
  host["src/host"] --> parser
```

## Trying it
```bash
winget install --id Microsoft.WindowsTerminal -e
```

## Cost and gotchas
Free. Windows 10 2004 minimum. Building requires Visual Studio 2026 and the Windows 11 SDK; a manual install does not update itself.

## What it is not
Not a shell: PowerShell, cmd or bash remain separate. No Linux or macOS version.

## Alternatives
No alternative repository named in the README.

## For you
Use it if your workstation runs Windows with WSL: it is the reference terminal for working on Linux environments from Windows.
