# rainxchzed/Github-Store

> Cross-platform **app store** installing GitHub and Forgejo releases, for end users.

## The problem
Installing free software from releases means hunting for the right file and tracking updates by hand.

## What it actually does
Komi Store discovers projects on GitHub, Codeberg and other Forgejo or Gitea forges, displays their releases, installs and manages apps, with download mirrors, collections and 14 languages. Written in Kotlin Multiplatform.

## How it is wired
```mermaid
flowchart TD
  A["androidApp"] --> C["composeApp"]
  C --> D["feature/details"]
  C --> S["feature/search"]
  D --> P["core/presentation"]
  S --> P
  P --> M["core/domain"]
  DA["core/data"] --> M
```

## Trying it
```powershell
winget install zed.rainxch.githubstore
```
```bash
brew tap komi-store/komi-store
brew install --cask komi-store
```

## Cost and gotchas
Free under Apache-2.0. On macOS, the app is not notarized and requires manual approval.

## What it is not
Not a verified repository: the project controls neither the safety nor the content of the installers. Installing from it is at your own risk.

## Alternatives
Not documented.

## For you
Keep an eye on it as a personal convenience, but not on a work machine, since the installed binaries are not verified.
