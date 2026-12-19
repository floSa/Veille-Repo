# selvoxel/corestrap

> Third-party replacement for the Roblox launcher (formerly Bloxstrap) that adds settings and fixes, for Windows players.

## The problem
The official Roblox launcher offers few launch and appearance settings.

## What it actually does
A Windows bootstrapper in WPF that replaces Roblox's. The README does not detail the features: it points to the corestrap.app site, the wiki and the FAQ. It announces that Bloxstrap became Corestrap on November 28, 2026 and that the project is in maintenance mode: issues and pull requests are not followed.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart TD
  A[Corestrap] --> B[Lanceur Roblox]
  A --> C[Interface WPF UI fork]
  A --> D[Signature SignPath]
  A --> E[Site et wiki]
```

## Trying it
No command is documented: download from corestrap.app or the repository releases.

## Cost and gotchas
Free. Windows only (WPF). The README warns against fake download sites. Over 1,400 open issues, left unhandled in maintenance mode. The UI library is an old fork.

## What it is not
Not an official Roblox tool, not a development tool. No active development announced.

## Alternatives
No alternative cited in the README.

## For you
Ignore: a gaming utility unrelated to data / AI / MLOps, and in maintenance only.
