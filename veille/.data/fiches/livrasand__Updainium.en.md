# livrasand/Updainium

> Desktop application that tracks the GitHub, GitLab or Gitea releases of your software and updates it.

## The problem
Software distributed only through releases (exe, dmg, AppImage) goes through no package manager and becomes outdated without warning.

## What it actually does
You add a repository URL. The application watches its releases, picks the installer matching your OS and architecture, checks the SHA-256 if published, then opens the installer after your approval. It detects the installed version, manages local plugins and backs up the list as JSON or Gist.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.

```mermaid
flowchart LR
  A[URL du dépôt] --> B[Surveillance des releases]
  B --> C[Choix de l'asset OS/arch]
  C --> D[Téléchargement HTTPS + SHA-256]
  D --> E[Confirmation utilisateur]
  E --> F[Ouverture de l'installeur]
```

## Trying it
No command documented in the README: download an installer from the releases, then paste a repository URL (for example `https://github.com/livrasand/Updainium`) into the application.

## Cost and gotchas
Free, no account. Unsigned binaries: Gatekeeper on macOS, SmartScreen on Windows. An optional GitHub token raises API limits. Updainium's own updates are manual.

## What it is not
It is not a package manager: it complements apt, winget or Homebrew. It installs nothing silently. Private repositories are not a documented use.

## Alternatives
Obtainium: the Android version that Updainium draws inspiration from.

## For you
Worth watching: useful for tracking tools published only as releases on your machine, but outside the data / AI core and maintained by a single person.
