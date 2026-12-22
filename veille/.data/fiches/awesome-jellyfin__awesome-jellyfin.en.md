# awesome-jellyfin/awesome-jellyfin

> **List of plugins, themes and tools for Jellyfin**, for those who host their media server.

## The problem
Jellyfin extensions are scattered and their maintenance status is unknown.

## What it actually does
Sorts plugins and applications by category, with markers for compatibility, beta, abandonment or payment.
Themes and clients are in separate files.

## How it is wired
```mermaid
flowchart TD
  RM["README.md"] --> TH["THEMES.md"]
  RM --> CL["CLIENTS.md"]
  RM --> CT["CONTRIBUTING.md"]
  CT --> CC["CODE-OF-CONDUCT.md"]
  RM --> LC["LICENSE"]
```

## Trying it
Nothing to install, no documented command.

## Cost and gotchas
Free, CC0. The extensions are third-party: check their code before installing them on the server.

## What it is not
It is not Jellyfin nor a security audit of the plugins.

## Alternatives
No alternative named in the README.

## For you
Skip for work: a hobby; the only thing to note is some local uses of Whisper for subtitles.
