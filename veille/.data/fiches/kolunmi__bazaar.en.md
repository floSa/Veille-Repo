# kolunmi/bazaar

> **Flatpak app store** for GNOME, whose repository has moved to GitLab.

## The problem
Finding and installing Flatpak applications requires an interface for searching and tracking installations.

## What it actually does
Judging by the code, a GTK application in C queries Flathub and Flatpak repositories.
It offers search and curated views, and installs via a transaction manager and workers.
This GitHub repository has not been kept up to date since 18 August 2026.

## How it is wired
```mermaid
flowchart TD
  M["src/main.c"] --> A["bz-application.c"]
  A --> W["bz-window.c"]
  A --> F["bz-flatpak-instance.c"]
  A --> T["bz-transaction-manager.c"]
  T --> D["bz-download-worker.c"]
  W --> S["bz-search-engine.c"]
  S --> H["bz-flathub-state.c"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free. The up-to-date code, tickets and contributions are on gitlab.gnome.org/World/bazaar.

## What it is not
Not the reference source: it is a frozen copy. The README describes neither features nor installation.

## Alternatives
No alternative repository named in the README, apart from the new GitLab address.

## For you
Skip here: archived repository, and a desktop app store brings nothing to data work.
