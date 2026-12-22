# Eugeny/tabby

> **Terminal emulator** with SSH and serial clients, for Windows, macOS and Linux.

## The problem
Juggling a terminal, SSH client, file transfer and serial console fragments the work.

## What it actually does
Electron app with tabs, panes, shell profiles and an SSH connection manager (port forwarding, jump hosts, agent).
Secrets kept in an encrypted container.
Plugins install from the settings, including an MCP server.

## How it is wired
```mermaid
flowchart TD
  main["tabby-electron"] --> entry["entry.ts"]
  entry --> loader["pluginManager.ts"]
  loader --> ssh["tabby-ssh"]
  loader --> serial["tabby-serial"]
  loader --> local["tabby-local"]
  local --> pty["pty.ts"]
  entry --> xterm["xtermFrontend.ts"]
```

## Trying it
No documented command: download the latest release or use the Debian or RPM repositories.

## Cost and gotchas
Free under MIT. Memory-hungry, as the README admits; nearly 2,900 open issues.

## What it is not
Not a shell, nor a replacement for Cygwin, nor a lightweight terminal.

## Alternatives
- Conemu: cited by the README when memory matters.
- Alacritty: a lighter terminal, same reason.

## For you
Handy if you connect to several compute servers from Windows; otherwise your current terminal is enough.
