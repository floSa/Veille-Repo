# steipete/RepoBar

> **GitHub dashboard** in the macOS menu bar, for maintainers of several repositories.

## The problem
Tracking issues, PRs, CI and releases across many repositories multiplies tabs.

## What it actually does
Shows issues, PRs, CI, releases, activity and API quotas per repository.
Links local checkouts: branch, modified files, ahead and behind, fast-forward sync.
SQLite cache, and a `repobar` CLI with JSON output.

## How it is wired
```mermaid
flowchart TD
  M["Status Menu"] --> S["AppState.swift"]
  S --> G["GitHubClient.swift"]
  S --> C["Persistent Cache"]
  S --> L["Checkout Discovery"]
  A["Account Manager"] --> T["TokenStore.swift"]
  CLI["CLIEntry.swift"] --> G
```

## Trying it
```bash
brew install --cask repobar
repobar repos --sort prs --plain
repobar cache status --json
```

## Cost and gotchas
macOS 15 minimum. GitHub sign-in required; private organisation repositories need the GitHub App installed or a token.

## What it is not
Not a full Git client.
Nothing outside GitHub: neither GitLab nor Bitbucket is mentioned.

## Alternatives
No alternative named in the README.

## For you
Watch if you juggle many repositories on a Mac: the JSON CLI can feed tracking scripts.
